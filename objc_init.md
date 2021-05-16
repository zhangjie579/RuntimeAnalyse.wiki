```objc
void _objc_init(void) {
    // 1.保证只初始化1次
    static bool initialized = false;
    if (initialized) return;
    initialized = true;
    
    // 各种init，环境，线程，静态库，锁
    environ_init();
    tls_init();
    static_init();
    lock_init();
    exception_init();

    /*
     1.map_images的主要逻辑在_read_images函数内，加载class，protocol，method
     2.load_images: 执行load方法 super -> child -> category
     
     该方法的调用时机是，当oc对象、镜像（images）被映射（mapped），未被映射（unmapped），以及被初始化了（initialized）
     回调、监听方法。比如，当所有的images以及section为“objc-image-info”被加载之后会回调mapped方法
     */
    _dyld_objc_notify_register(&map_images, load_images, unmap_image);
}
```

#### 初始化init相关
```objc
/// 线程初始化
void tls_init(void) {
    _objc_pthread_key = TLS_DIRECT_KEY;
    pthread_key_init_np(TLS_DIRECT_KEY, &_objc_pthread_destroyspecific);
}

extern void _destroyInitializingClassList(struct _objc_initializing_classes *list);
/// 销毁
void _objc_pthread_destroyspecific(void *arg)
{
    _objc_pthread_data *data = (_objc_pthread_data *)arg;
    if (data != NULL) {
        _destroyInitializingClassList(data->initializingClasses);
        _destroySyncCache(data->syncCache);
        _destroyAltHandlerList(data->handlerList);
        for (int i = 0; i < (int)countof(data->printableNames); i++) {
            if (data->printableNames[i]) {
                free(data->printableNames[i]);
            }
        }

        // add further cleanup here...

        free(data);
    }
}

/// 找出__objc_init_func section的数据，获取了Initializer指针，然后按顺序调用
/// C++ static对象的初始化方法放在`__objc_init_func`段
/// 比如: __attribute__((constructor)) void kc_test() { ... }
static void static_init() {
    size_t count;
    auto inits = getLibobjcInitializers(&_mh_dylib_header, &count);
    for (size_t i = 0; i < count; i++) {
        inits[i](); // 执行函数
    }
}

// 获取“section”的数据
template <typename T>
T* getDataSection(const headerType *mhdr, const char *sectname,
                  size_t *outBytes, size_t *outCount)
{
    unsigned long byteCount = 0;
    T* data = (T*)getsectiondata(mhdr, "__DATA", sectname, &byteCount);
    // 常量
    if (!data) {
        data = (T*)getsectiondata(mhdr, "__DATA_CONST", sectname, &byteCount);
    }
    // 变
    if (!data) {
        data = (T*)getsectiondata(mhdr, "__DATA_DIRTY", sectname, &byteCount);
    }
    if (outBytes) *outBytes = byteCount;
    if (outCount) *outCount = byteCount / sizeof(T);
    return data;
}

// 获取“section”的数据
#define GETSECT(name, type, sectname)                                   \
    type *name(const headerType *mhdr, size_t *outCount) {              \
        return getDataSection<type>(mhdr, sectname, nil, outCount);     \
    }                                                                   \
    type *name(const header_info *hi, size_t *outCount) {               \
        return getDataSection<type>(hi->mhdr(), sectname, nil, outCount); \
    }

//      function name                 content type     section name
GETSECT(_getObjc2SelectorRefs,        SEL,             "__objc_selrefs");
GETSECT(_getObjc2MessageRefs,         message_ref_t,   "__objc_msgrefs");
GETSECT(_getObjc2ClassRefs,           Class,           "__objc_classrefs");
GETSECT(_getObjc2SuperRefs,           Class,           "__objc_superrefs");
GETSECT(_getObjc2ClassList,           classref_t,      "__objc_classlist");
GETSECT(_getObjc2NonlazyClassList,    classref_t,      "__objc_nlclslist");
GETSECT(_getObjc2CategoryList,        category_t *,    "__objc_catlist");
GETSECT(_getObjc2NonlazyCategoryList, category_t *,    "__objc_nlcatlist");
GETSECT(_getObjc2ProtocolList,        protocol_t *,    "__objc_protolist");
GETSECT(_getObjc2ProtocolRefs,        protocol_t *,    "__objc_protorefs");
/// 存的是函数地址address, 没参数
GETSECT(getLibobjcInitializers,       UnsignedInitializer, "__objc_init_func");
```

## map_images - 当image被dyld加载到内存后，会调用

```objc
void map_images(unsigned count, const char * const paths[],
           const struct mach_header * const mhdrs[]) {
    // lock: c++对象；初始化的时候lock，销毁的时候unlock
    mutex_locker_t lock(runtimeLock);
    return map_images_nolock(count, paths, mhdrs);
}

/*
 拿到dlyd传过来的header，进行封装
 初始化selector
 初始化 autorelease pool page
 读取images
 
 mhCount：mach-o header count，即mach-o header 个数
 mhPaths：mach-o header Paths，即header的路径数组
 mhdrs：mach-o headers，即headers
 */
void map_images_nolock(unsigned mhCount, const char * const mhPaths[],
                  const struct mach_header * const mhdrs[]) {
    // 该tag表明是否是第一次调用该方法
    static bool firstTime = YES;
    // 头信息列表
    header_info *hList[mhCount];
    uint32_t hCount; // images的数量
    size_t selrefCount = 0; // 方法数量

    // Find all images with Objective-C metadata.
    hCount = 0;

    // Count classes. Size various table based on the total.
    int totalClasses = 0;
    int unoptimizedTotalClasses = 0;
    {
        // 遍历头部信息
        uint32_t i = mhCount;
        while (i--) {
            const headerType *mhdr = (const headerType *)mhdrs[i];
            // 给原始的头信息添加其他必要信息
            // mach_header转换为header_info类型
            auto hi = addHeader(mhdr, mhPaths[i], totalClasses, unoptimizedTotalClasses);
            if (!hi) {
                // no objc data in this entry
                continue;
            }
            // 如果该头信息是可执行文件类型，则给方法个数添加相应值
            if (mhdr->filetype == MH_EXECUTE) {
                // Size some data structures based on main executable's size
                size_t count;
                _getObjc2SelectorRefs(hi, &count); // __objc_selrefs
                selrefCount += count;
                _getObjc2MessageRefs(hi, &count); // __objc_msgrefs
                selrefCount += count;
            }
            
            hList[hCount++] = hi;
        }
    }

    // Perform one-time runtime initialization that must be deferred until
    // the executable itself is found. This needs to be done before
    // further initialization.
    // (The executable may not be present in this infoList if the
    // executable does not contain Objective-C code but Objective-C
    // is dynamically loaded later.
    if (firstTime) {
        sel_init(selrefCount);
        arr_init();
    }

    if (hCount > 0) {
        // 读取镜像 👻
        _read_images(hList, hCount, totalClasses, unoptimizedTotalClasses);
    }

    firstTime = NO;
}
```

```objc
/// 自动释放池、引用计数表初始化
void arr_init(void) {
    // 初始化自动释放池autorelease pool
    AutoreleasePoolPage::init();
    // 初始化引用计数表 side table
    SideTableInit();
}

void sel_init(size_t selrefCount) {
    // save this value for later
    SelrefCount = selrefCount;
    
    // Register selectors used by libobjc

#define s(x) SEL_##x = sel_registerNameNoLock(#x, NO)
#define t(x,y) SEL_##y = sel_registerNameNoLock(#x, NO)

    mutex_locker_t lock(selLock);
    // SEL_load
    s(load);
    s(initialize);
    t(resolveInstanceMethod:, resolveInstanceMethod);
    t(resolveClassMethod:, resolveClassMethod);
    t(.cxx_construct, cxx_construct);
    t(.cxx_destruct, cxx_destruct);
    s(retain);
    s(release);
    s(autorelease);
    s(retainCount);
    s(alloc);
    t(allocWithZone:, allocWithZone);
    s(dealloc);
    s(copy);
    s(new);
    t(forwardInvocation:, forwardInvocation);
    t(_tryRetain, tryRetain);
    t(_isDeallocating, isDeallocating);
    s(retainWeakReference);
    s(allowsWeakReference);

#undef s
#undef t
}

SEL sel_registerNameNoLock(const char *name, bool copy) {
    return __sel_registerName(name, 0, copy);  // NO lock, maybe copy
}

static NXMapTable *namedSelectors;

/// selector注册到哈希表
static SEL __sel_registerName(const char *name, bool shouldLock, bool copy) {
    SEL result = 0;

    if (shouldLock) selLock.assertUnlocked();
    else selLock.assertLocked();

    if (!name) return (SEL)0;
    
    // 条件锁
    conditional_mutex_locker_t lock(selLock, shouldLock);
    // 从map中找sel
    if (namedSelectors) {
        result = (SEL)NXMapGet(namedSelectors, name);
    }
    if (result) return result;

    // 没有map, 就init
    if (!namedSelectors) {
        namedSelectors = NXCreateMapTable(NXStrValueMapPrototype,
                                          (unsigned)SelrefCount);
    }
    // 添加到map
    if (!result) {
        result = sel_alloc(name, copy);
        // fixme choose a better container (hash not map for starters)
        NXMapInsert(namedSelectors, sel_getName(result), result);
    }
    return result;
}

/// 初始化引用计数表
static void SideTableInit() {
    // 用后面的初始化SideTableBuf, 它为static
    new (SideTableBuf) StripedMap<SideTable>();
}

```

#### _read_images

```objc
/*
 加载所有类到类的gdb_objc_realized_classes表中
 
 fix up
     * __objc_classrefs
     * __objc_superrefs
     * __objc_selrefs
     * __objc_protolist

 __objc_classlist注册到哈希表
 __objc_selrefs注册到哈希表
 __objc_protolist注册到哈希表
    * 作用: 为了运行时注册protocol(objc_registerProtocol), 获取protocol list, 根据name -> protocol, ...

 __objc_nlclslist 实现load方法的class
     * 初始化class(realizeClass), 进行rw，ro等操作

 unattached的category添加到哈希表, 到时候添加到对应class
 */
void  _read_images(header_info **hList, uint32_t hCount, int totalClasses, int unoptimizedTotalClasses)
{
    header_info *hi;
    uint32_t hIndex;
    size_t count;
    size_t i;
    Class *resolvedFutureClasses = nil;
    size_t resolvedFutureClassCount = 0;
    static bool doneOnce;
    TimeLogger ts(PrintImageTimes);

    runtimeLock.assertLocked();

#define EACH_HEADER \
    hIndex = 0;         \
    hIndex < hCount && (hi = hList[hIndex]); \
    hIndex++

    if (!doneOnce) {
        doneOnce = YES;

# if TARGET_OS_OSX
        // app有__DATA段__objc_rawisa节的话, DisableNonpointerIsa为true
        for (EACH_HEADER) {
            if (hi->mhdr()->filetype != MH_EXECUTE) continue;
            unsigned long size;
            if (getsectiondata(hi->mhdr(), "__DATA", "__objc_rawisa", &size)) {
                DisableNonpointerIsa = true;
            }
            break;  // assume only one MH_EXECUTE image
        }
# endif
        
        initializeTaggedPointerObfuscator();

        // namedClasses: Preoptimized预优化的class不在table内.
        // 4/3 is NXMapTable's load factor 加载因子
        // 实例化存储类的哈希表，并且根据当前类数量做动态扩容
        int namedClassesSize =
            (isPreoptimized() ? unoptimizedTotalClasses : totalClasses) * 4 / 3;
        // 创建map
        gdb_objc_realized_classes =
            NXCreateMapTable(NXStrValueMapPrototype, namedClassesSize);
        
        allocatedClasses = NXCreateHashTable(NXPtrPrototype, 0, nil);
    }


    // Discover classes. Fix up unresolved future classes. Mark bundle classes. 发现class。 修复未解决的未来类。 标记捆绑类

    for (EACH_HEADER) {
        // 从编译后的类列表中取出所有类，获取到的是一个classref_t类型的指针
        classref_t *classlist = _getObjc2ClassList(hi, &count);
        
        if (!mustReadClasses(hi)) {
            // Image is sufficiently optimized that we need not call readClass()
            continue;
        }

        bool headerIsBundle = hi->isBundle();
        // 预优化
        bool headerIsPreoptimized = hi->isPreoptimized();

        for (i = 0; i < count; i++) {
            // 获取class
            Class cls = (Class)classlist[i];
            // 插入class到哈希表
            Class newCls = readClass(cls, headerIsBundle, headerIsPreoptimized);

            if (newCls != cls  &&  newCls) {
                // Class was moved but not deleted. Currently this occurs
                // only when the new class resolved a future class.
                // Non-lazily realize the class below.
                resolvedFutureClasses = (Class *)
                    realloc(resolvedFutureClasses,
                            (resolvedFutureClassCount+1) * sizeof(Class));
                resolvedFutureClasses[resolvedFutureClassCount++] = newCls;
            }
        }
    }

    // 修复重新映射的类
    // Class list and nonlazy class list remain unremapped.
    // Class refs and super refs are remapped for message dispatching.
    
    if (!noClassesRemapped()) {
        for (EACH_HEADER) {
            Class *classrefs = _getObjc2ClassRefs(hi, &count);
            for (i = 0; i < count; i++) {
                remapClassRef(&classrefs[i]);
            }
            // fixme why doesn't test future1 catch the absence of this?
            classrefs = _getObjc2SuperRefs(hi, &count);
            for (i = 0; i < count; i++) {
                remapClassRef(&classrefs[i]);
            }
        }
    }

    ts.log("IMAGE TIMES: remap classes");

    // Fix up @selector references 将所有sel注册到哈希表
    static size_t UnfixedSelectors;
    {
        mutex_locker_t lock(selLock);
        for (EACH_HEADER) {
            if (hi->isPreoptimized()) continue;
            
            bool isBundle = hi->isBundle();
            // 获取all sel
            SEL *sels = _getObjc2SelectorRefs(hi, &count);
            UnfixedSelectors += count;
            for (i = 0; i < count; i++) {
                const char *name = sel_cname(sels[i]);
                // selector注册到哈希表
                sels[i] = sel_registerNameNoLock(name, isBundle);
            }
        }
    }

    ts.log("IMAGE TIMES: fix up selector references");

    // Discover protocols. Fix up protocol refs. 遍历所有协议列表，并且将列表加载到protocol的哈希表中
    for (EACH_HEADER) {
        extern objc_class OBJC_CLASS_$_Protocol;
        // cls = Protocol类，所有协议和对象的结构体都类似，isa都对应Protocol类
        Class cls = (Class)&OBJC_CLASS_$_Protocol;
        assert(cls);
        // 获取Protocol哈希表
        NXMapTable *protocol_map = protocols();
        bool isPreoptimized = hi->isPreoptimized();
        bool isBundle = hi->isBundle();

        // 从编译器中读取并初始化protocol
        protocol_t **protolist = _getObjc2ProtocolList(hi, &count);
        for (i = 0; i < count; i++) {
            // 插入protocol到哈希表
            readProtocol(protolist[i], cls, protocol_map,
                         isPreoptimized, isBundle);
        }
    }

    ts.log("IMAGE TIMES: discover protocols");

    // Fix up @protocol references
    // Preoptimized images may have the right
    // answer already but we don't know for sure.
    for (EACH_HEADER) {
        protocol_t **protolist = _getObjc2ProtocolRefs(hi, &count);
        for (i = 0; i < count; i++) {
            // 重新分配
            remapProtocolRef(&protolist[i]);
        }
    }

    ts.log("IMAGE TIMES: fix up @protocol references");

    // Realize non-lazy classes (for +load methods and static instances)
    for (EACH_HEADER) {
        classref_t *classlist =
            _getObjc2NonlazyClassList(hi, &count);
        for (i = 0; i < count; i++) {
            Class cls = remapClass(classlist[i]);
            if (!cls) continue;
            
            addClassTableEntry(cls);
            // 初始化class
            realizeClass(cls);
        }
    }

    ts.log("IMAGE TIMES: realize non-lazy classes");

    // Realize newly-resolved future classes, in case CF manipulates them
    if (resolvedFutureClasses) {
        for (i = 0; i < resolvedFutureClassCount; i++) {
            realizeClass(resolvedFutureClasses[i]);
            resolvedFutureClasses[i]->setInstancesRequireRawIsa(false/*inherited*/);
        }
        free(resolvedFutureClasses);
    }

    ts.log("IMAGE TIMES: realize future classes");

    // Discover categories.
    for (EACH_HEADER) {
        category_t **catlist =
            _getObjc2CategoryList(hi, &count);
        bool hasClassProperties = hi->info()->hasCategoryClassProperties();

        for (i = 0; i < count; i++) {
            category_t *cat = catlist[i];
            Class cls = remapClass(cat->cls);

            if (!cls) {
                // Category's target class is missing (probably weak-linked).
                // Disavow any knowledge of this category.
                catlist[i] = nil;
                continue;
            }

            // Process this category.
            // First, register the category with its target class.
            // Then, rebuild the class's method lists (etc) if
            // the class is realized.
            bool classExists = NO;
            if (cat->instanceMethods ||  cat->protocols
                ||  cat->instanceProperties) {
                // category添加到map
                addUnattachedCategoryForClass(cat, cls, hi);
                if (cls->isRealized()) {
                    remethodizeClass(cls);
                    classExists = YES;
                }
                if (PrintConnecting) {
                    _objc_inform("CLASS: found category -%s(%s) %s",
                                 cls->nameForLogging(), cat->name,
                                 classExists ? "on existing class" : "");
                }
            }

            if (cat->classMethods  ||  cat->protocols
                ||  (hasClassProperties && cat->_classProperties))
            {
                addUnattachedCategoryForClass(cat, cls->ISA(), hi);
                if (cls->ISA()->isRealized()) {
                    remethodizeClass(cls->ISA());
                }
                if (PrintConnecting) {
                    _objc_inform("CLASS: found category +%s(%s)",
                                 cls->nameForLogging(), cat->name);
                }
            }
        }
    }

    ts.log("IMAGE TIMES: discover categories");

    // Category discovery MUST BE LAST to avoid potential races
    // when other threads call the new category code before
    // this thread finishes its fixups.

    // +load handled by prepare_load_methods()

    if (DebugNonFragileIvars) {
        realizeAllClasses();
    }

#undef EACH_HEADER
}

Class readClass(Class cls, bool headerIsBundle, bool headerIsPreoptimized) {
    const char *mangledName = cls->mangledName();
    
    // class没有super获取weak link
    if (missingWeakSuperclass(cls)) {
        // No superclass (probably weak-linked).
        // Disavow any knowledge of this subclass.
        addRemappedClass(cls, nil);
        cls->superclass = nil;
        return nil;
    }

    Class replacing = nil;
    if (Class newCls = popFutureNamedClass(mangledName)) {
        
        class_rw_t *rw = newCls->data();
        const class_ro_t *old_ro = rw->ro;
        // cls copy到 newCls
        memcpy(newCls, cls, sizeof(objc_class));
        // 设置ro
        rw->ro = (class_ro_t *)newCls->data();
        // 设置rw
        newCls->setData(rw);
        // 是否旧的ro
        freeIfMutable((char *)old_ro->name);
        free((void *)old_ro);
        
        // 更新map
        addRemappedClass(cls, newCls);
        
        replacing = cls;
        cls = newCls;
    }
    
    if (headerIsPreoptimized  &&  !replacing) {
        // class list built in shared cache
        // fixme strict assert doesn't work because of duplicates
        // assert(cls == getClass(name));
        assert(getClass(mangledName));
    } else {
        addNamedClass(cls, mangledName, replacing);
        addClassTableEntry(cls);
    }

    // for future reference: shared cache never contains MH_BUNDLEs
    if (headerIsBundle) {
        cls->data()->flags |= RO_FROM_BUNDLE;
        cls->ISA()->data()->flags |= RO_FROM_BUNDLE;
    }
    
    return cls;
}

/// 保存class
static void addNamedClass(Class cls, const char *name, Class replacing = nil) {
    runtimeLock.assertLocked();
    Class old;
    // 1.有旧的, 并且旧的 != replacing
    if ((old = getClass(name))  &&  old != replacing) {
        // 添加到nonMetaClasses [class.isa : class]
        addNonMetaClass(cls);
    } else {
        // 2.保存到gdb_objc_realized_classes
        NXMapInsert(gdb_objc_realized_classes, name, cls);
    }
}

/// 将category_t添加到list中，并通过NXMapInsert更新所属类的category列表
static void addUnattachedCategoryForClass(category_t *cat, Class cls,
                                          header_info *catHeader)
{
    runtimeLock.assertLocked();

    // 获取到未添加的category哈希表
    NXMapTable *cats = unattachedCategories();
    category_list *list;
    // 获取到buckets中的value，并向value对应的数组中添加category
    list = (category_list *)NXMapGet(cats, cls);
    if (!list) {
        list = (category_list *)
            calloc(sizeof(*list) + sizeof(list->list[0]), 1);
    } else {
        list = (category_list *)
            realloc(list, sizeof(*list) + sizeof(list->list[0]) * (list->count + 1));
    }
    // 替换之前的list字段
    list->list[list->count++] = (locstamped_category_t){cat, catHeader};
    NXMapInsert(cats, cls, list);
}

static void remethodizeClass(Class cls) {
    category_list *cats;
    bool isMeta;

    runtimeLock.assertLocked();

    isMeta = cls->isMetaClass();

    // 从category哈希表获取
    if ((cats = unattachedCategoriesForClass(cls, false/*not realizing*/))) {
        // category添加到class
        attachCategories(cls, cats, true /*flush caches*/);
        free(cats);
    }
}
```







