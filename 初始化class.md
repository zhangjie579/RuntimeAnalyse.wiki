### 关于class的初始化时机
* 非懒加载的class(`__objc_nlclslist`这个段), 即实现了load方法的class - 加载镜像的时候初始化
* 非懒加载的category(`__objc_nlcatlist`), `prepare_load_methods`的时候调用
* 其他 - 第一次调用class的方法时初始化

![realizeClass方法调用者](https://github.com/zhangjie579/RuntimeAnalyse/blob/master/img/realizeClass_callers.png)

### realizeClass

```objc
/*
 1. 递归 realizeClass supercls
 2. 递归 realizeClass metacls
 3. realizeClass 自己
     * 初始化isa
     * instanceSize
     * c++构造、析构函数
     * 有super clas添加到子类列表; 否则添加到root class
     * ro中的method、属性、协议合并到rw
     * 合并category到class

作用:
 * 将属性都合并到了rw中
 * 确定了方法列表的顺序
 */
static Class realizeClass(Class cls) {
    runtimeLock.assertLocked();

    const class_ro_t *ro;
    class_rw_t *rw;
    Class supercls;
    Class metacls;
    bool isMeta;

    // 1.找不到cls, cls已经初始化了 -> return
    if (!cls) return nil;
    if (cls->isRealized()) return cls;

    // 2.通过ro初始化rw
    ro = (const class_ro_t *)cls->data();
    if (ro->flags & RO_FUTURE) {
        // This was a future class. rw data is already allocated.
        // 后面再初始化, 现在data其实是class_ro_t
        rw = cls->data();
        ro = cls->data()->ro;
        cls->changeInfo(RW_REALIZED|RW_REALIZING, RW_FUTURE);
    } else {
        // 正常的class, 分配rw内存
        rw = (class_rw_t *)calloc(sizeof(class_rw_t), 1);
        rw->ro = ro;
        rw->flags = RW_REALIZED|RW_REALIZING;
        cls->setData(rw);
    }

    isMeta = ro->flags & RO_META;
    rw->version = isMeta ? 7 : 0;  // old runtime went up to 6

    // 3.递归初始化super class, 元类
    supercls = realizeClass(remapClass(cls->superclass));
    metacls = realizeClass(remapClass(cls->ISA()));

    // 4.设置superclass、isa
    cls->superclass = supercls;
    cls->initClassIsa(metacls);

    // 5.设置instanceSize, 如果它不存在
    cls->setInstanceSize(ro->instanceSize);

    // Copy some flags from ro to rw 从ro中拷贝一些flags到rw
    if (ro->flags & RO_HAS_CXX_STRUCTORS) {
        cls->setHasCxxDtor();
        if (! (ro->flags & RO_HAS_CXX_DTOR_ONLY)) {
            cls->setHasCxxCtor();
        }
    }

    // Connect this class to its superclass's subclass lists (添加class到superclass的子类列表)
    if (supercls) {
        addSubclass(supercls, cls);
    } else { // 没有super cls是根类
        addRootClass(cls);
    }

    // 6.合并分类
    methodizeClass(cls);

    return cls;
}
```

### methodizeClass - 合并class的数据
* `attachLists`可以看出每次新加的数据都是再最前面
* category是最后加入的, so它的数据都是在最前面

```objc
/// 合并数据到class的rw
static void methodizeClass(Class cls) {
    // 1.获取一些数据
    
    // 是否是元类
    bool isMeta = cls->isMetaClass();
    auto rw = cls->data();
    auto ro = rw->ro;

    // 2.添加方法列表到rw
    method_list_t *list = ro->baseMethods();
    if (list) {
        rw->methods.attachLists(&list, 1);
    }

    // 3.添加property到rw
    property_list_t *proplist = ro->baseProperties;
    if (proplist) {
        rw->properties.attachLists(&proplist, 1);
    }

    // 4.添加protocol到rw
    protocol_list_t *protolist = ro->baseProtocols;
    if (protolist) {
        rw->protocols.attachLists(&protolist, 1);
    }

    // 5.NSObject的元类添加initialize方法
    if (cls->isRootMetaclass()) {
        addMethod(cls, SEL_initialize, (IMP)&objc_noop_imp, "", NO);
    }

    // 6.添加分类列表
    category_list *cats = unattachedCategoriesForClass(cls, true /*realizing*/);
    attachCategories(cls, cats, false /*don't flush caches*/);
}

/// 添加category的属性到class，具体是到rw内
static void attachCategories(Class cls, category_list *cats, bool flush_caches) {
    // 1.是否为元类
    bool isMeta = cls->isMetaClass();

    // 2.分配内存
    // fixme rearrange to remove these intermediate allocations
    method_list_t **mlists = (method_list_t **)
        malloc(cats->count * sizeof(*mlists));
    property_list_t **proplists = (property_list_t **)
        malloc(cats->count * sizeof(*proplists));
    protocol_list_t **protolists = (protocol_list_t **)
        malloc(cats->count * sizeof(*protolists));

    // Count backwards through cats to get newest categories first
    
    // 3.对应方法、property、protocol的个数, 也能做为index
    int mcount = 0;
    int propcount = 0;
    int protocount = 0;
    
    // 4.category的个数
    int i = cats->count;
    bool fromBundle = NO;
    
    // 5.遍历category的子category
    while (i--) {
        // locstamped_category_t里面有category_t
        auto& entry = cats->list[i];

        // 5.1.把category_t的方法添加到mlists
        method_list_t *mlist = entry.cat->methodsForMeta(isMeta);
        if (mlist) {
            mlists[mcount++] = mlist;
            fromBundle |= entry.hi->isBundle();
        }

        // 5.2.添加property
        property_list_t *proplist = 
            entry.cat->propertiesForMeta(isMeta, entry.hi);
        if (proplist) {
            proplists[propcount++] = proplist;
        }

        // 5.2.添加protolist
        protocol_list_t *protolist = entry.cat->protocols;
        if (protolist) {
            protolists[protocount++] = protolist;
        }
    }

    // 6.获取rw, 并将method，property，protocol 添加上去
    auto rw = cls->data();
    
    // 7.合并方法、protocol、property
    prepareMethodLists(cls, mlists, mcount, NO, fromBundle);
    // 它还是把添加的放到最前面
    rw->methods.attachLists(mlists, mcount);
    // 回收资源
    free(mlists);
    // 删除class、子类的方法cache
    if (flush_caches  &&  mcount > 0) flushCaches(cls);

    rw->properties.attachLists(proplists, propcount);
    free(proplists);

    rw->protocols.attachLists(protolists, protocount);
    free(protolists);
}
```

### ×××_array_t - rw中数据的结构

```objc
method_array_t methods;
property_array_t properties;
protocol_array_t protocols;

/// 全部共用的list_array_tt
/// 2维数组
class method_array_t : public list_array_tt<method_t, method_list_t>;
class property_array_t : public list_array_tt<property_t, property_list_t> ;
class protocol_array_t : public list_array_tt<protocol_ref_t, protocol_list_t> ;

template <typename Element, typename List>
class list_array_tt {
    /// 2维List
    struct array_t {
        uint32_t count;
        /// 等价于 List **, 数组指针
        List* lists[0];

        /// 有count个list的array_t内存
        static size_t byteSize(uint32_t count) {
            return sizeof(array_t) + count*sizeof(lists[0]);
        }
        /// array_t所占内存
        size_t byteSize() {
            return byteSize(count);
        }
    };
 protected:
    /// 迭代器, List是泛型
    /// 可以看出为2维数组
    class iterator {
        /// 每一层的list
        List **lists;
        /// 最后一层的后一层
        List **listsEnd;
        /// list的迭代器
        typename List::iterator m, mEnd;
}
 private:
    /// union: 一次只有一种值
    union {
        /// 类型: array_t
        List* list;
        /// (array_t *)(arrayAndFlag & ~1);
        uintptr_t arrayAndFlag;
    };
}
```

### 合并数据
* 新方法的添加到旧方法前面

```objc
/// 将addedLists方法添加到进去, 并且放在原来方法的前面
void attachLists(List* const * addedLists, uint32_t addedCount) {
    if (addedCount == 0) return;

    // 1.是array
    if (hasArray()) {
        // 1.1.更新count
        uint32_t oldCount = array()->count;
        uint32_t newCount = oldCount + addedCount;
        // 1.2.重新分配newCount的内存的array
        setArray((array_t *)realloc(array(), array_t::byteSize(newCount)));
        // 1.3.更新array的count
        array()->count = newCount;
        // 1.4.这是old的method, 从addedCount开始, 可以看出它是放在new的后面
        memmove(array()->lists + addedCount, array()->lists,
                oldCount * sizeof(array()->lists[0]));
        // 1.5.这是新加的, 看出它是放在前面
        memcpy(array()->lists, addedLists,
               addedCount * sizeof(array()->lists[0]));
    }
    // 2.之前没list, 把list指向addedLists的地址
    else if (!list  &&  addedCount == 1) {
        // 0 lists -> 1 list
        list = addedLists[0];
    } 
    else {
        // 3.之前有list
        // list -> many lists
        List* oldList = list;
        // 3.1.之前有list为1, 否则为0
        uint32_t oldCount = oldList ? 1 : 0;
        // 3.2.加上新的count
        uint32_t newCount = oldCount + addedCount;
        // 3.3.重新分配newCount的array_t内存
        setArray((array_t *)malloc(array_t::byteSize(newCount)));
        // 3.4.更新count
        array()->count = newCount;
        // 3.5.有old, old放在后面
        if (oldList) array()->lists[addedCount] = oldList;
        // 3.6.把new的copy到开头
        // 参数说明: 开始地址, 数据, 所占内存
        memcpy(array()->lists, addedLists,
               addedCount * sizeof(array()->lists[0]));
    }
}
```
