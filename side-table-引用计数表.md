```objc
// iPhone的StripeCount = 8
alignas(StripedMap<SideTable>) static uint8_t SideTableBuf[sizeof(StripedMap<SideTable>)];

/// 初始化引用计数表
static void SideTableInit() {
    // 用后面的初始化SideTableBuf, 它为static
    new (SideTableBuf) StripedMap<SideTable>();
}

/// 获取引用计数表
static StripedMap<SideTable>& SideTables() {
    // reinterpret_cast: 任何类型指针 -> 其他任何一个类型的指针
    // SideTableBuf一个static对象, 在_objc_init的时候初始化, 值为: StripedMap<SideTable>()
    // StripedMap: 相当于Array, StripedMap<SideTable>() -> [SideTable]
    return *reinterpret_cast<StripedMap<SideTable>*>(SideTableBuf);
}
```

#### DisguisedPtr
```objc
/// T * 包装
template <typename T>
class DisguisedPtr {
    uintptr_t value;

    /// T* -> uintptr_t
    static uintptr_t disguise(T* ptr) {
        return -(uintptr_t)ptr;
    }

    /// uintptr_t -> T*
    static T* undisguise(uintptr_t val) {
        return (T*)-val;
    }

 public:
    /// 初始化
    DisguisedPtr() { }
    DisguisedPtr(T* ptr)
        : value(disguise(ptr)) { }
    // copy初始化
    DisguisedPtr(const DisguisedPtr<T>& ptr)
        : value(ptr.value) { }

    
    DisguisedPtr<T>& operator = (T* rhs) {
        value = disguise(rhs);
        return *this;
    }
    DisguisedPtr<T>& operator = (const DisguisedPtr<T>& rhs) {
        value = rhs.value;
        return *this;
    }

    operator T* () const {
        return undisguise(value);
    }
    T* operator -> () const {
        return undisguise(value);
    }
    T& operator * () const {
        return *undisguise(value);
    }
    T& operator [] (size_t i) const {
        return undisguise(value)[i];
    }
};
```

#### StripedMap
![强引用分析](https://github.com/zhangjie579/RuntimeAnalyse/blob/master/img/side_table/strong_retain.png)

```objc
enum { CacheLineSize = 64 };

/// 相当于 [T]
template<typename T>
class StripedMap {
#if TARGET_OS_IPHONE && !TARGET_OS_SIMULATOR
    enum { StripeCount = 8 };
#else
    enum { StripeCount = 64 };
#endif

    struct PaddedT {
        T value alignas(CacheLineSize);
    };

    // 数组, 个数为StripeCount
    PaddedT array[StripeCount];

    // 求哈希
    static unsigned int indexForPointer(const void *p) {
        // 转10进制
        uintptr_t addr = reinterpret_cast<uintptr_t>(p);
        return ((addr >> 4) ^ (addr >> 9)) % StripeCount;
    }

 public:
    T& operator[] (const void *p) {
        return array[indexForPointer(p)].value;
    }
    const T& operator[] (const void *p) const {
        return const_cast<StripedMap<T>>(this)[p];
    }

    void forceResetAll() {
        for (unsigned int i = 0; i < StripeCount; i++) {
            array[i].value.forceReset();
        }
    }

    const void *getLock(int i) {
        if (i < StripeCount) return &array[i].value;
        else return nil;
    }

    constexpr StripedMap() {}
};
```

#### SideTable

```objc
/// 等价于[objc_object * : size]
typedef objc::DenseMap<DisguisedPtr<objc_object>,size_t,true> RefcountMap;

struct SideTable {
    /// 自旋lock
    /// 采用分离锁, 是每个SideTable加锁, 而不是一整个加锁
    /// 引用计数的操作非常快, so用了自旋锁, 互斥锁适用于操作比较时间长的
    spinlock_t slock;
    /* 引用计数器, [对象内存地址 : 引用计数value]
     类型为: DenseMap
     C++的Map, 为什么Hash以后还需要个Map? 分块化
     把两个对象的内存管理都放到里同一个SideTable中, 需要再次调用table.refcnts.find(0x0000)找到他们真正的引用计数器, 这里是一个分流。内存中对象的数量实在是太庞大了通过第一个Hash表只是过滤了第一次，然后还需要再通过这个Map才能精确的定位到要找的对象的引用计数器
     */
    RefcountMap refcnts;
    /* 弱表, 哈希表[Key是所指对象的地址 : Value是weak指针的地址数组]
     1.初始化时：runtime会调用objc_initWeak函数，初始化一个新的weak指针指向对象的地址
     2.添加引用时：objc_initWeak函数会调用 objc_storeWeak() 函数， objc_storeWeak() 的作用是更新指针指向，创建对应的弱引用表。
     3.释放时，调用clearDeallocating函数。clearDeallocating函数首先根据对象地址获取所有weak指针地址的数组，然后遍历这个数组把其中的数据设为nil，最后把这个entry从weak表中删除，最后清理对象的记录
     */
    weak_table_t weak_table;

    /// 初始化
    SideTable() {
        memset(&weak_table, 0, sizeof(weak_table));
    }
    
    /// 析构函数
    ~SideTable() {
        _objc_fatal("Do not delete SideTable.");
    }

    void lock() { slock.lock(); }
    void unlock() { slock.unlock(); }
    void forceReset() { slock.forceReset(); }
};
```

## weak
1. 查找逻辑
    * 先根据objc的哈希值在 [side table] 中找出对应的side table
    * 再根据objc的值, 在side table的weak table中找到weak_entry_t
    * weak_entry_t又分2部分存储
    * <= 4: 用Array存
    * > 4: 用哈希表存
2. 删除 location
    * SideTables()[*location] -> SideTable.weak_table_t.weak_entry_t
    * 遍历weak_entry_t, 找到weak_entry_t.referent == *location 的
    * weak_entry_t是线性存储还是哈希存储, 从对应结构中删除 location
    * 可能需要降维处理, 哈希表 -> 线性表 -> 把整个weak_entry_t删掉
3. 存: __weak weakObjc1 = objc
    * 是否有old: SideTables()[weakObjc1];
        * 如果有, 先从old中删除
    * objc是否为nil, 为nil, 什么都不做
        * SideTable = SideTables()[objc];
        * 再跟objc, 从SideTable中找weak table, weak_entry_t.referent == objc
        * 往weak_entry_t中存
            * 线性表
                * 还没存满, 直接存
                * 满了, 用哈希表存, 并把数据都存到哈希表
            * 哈希表
                * 看看是否需要扩容
                * insert

#### 分析weak属性
```objc
/// hopper反汇编的代码
void * -[Test1 w2](void * self, void * _cmd) {
    rax = objc_loadWeakRetained(&self->_w2);
    rax = [rax autorelease];
    return rax;
}

void -[Test1 setW2:](void * self, void * _cmd, void * arg2) {
    objc_storeWeak(&self->_w2, arg2);
    return;
}
```

#### 源码

```objc
id objc_initWeak(id *location, id newObj) {
    if (!newObj) {
        *location = nil;
        return nil;
    }

    return storeWeak<DontHaveOld, DoHaveNew, DoCrashIfDeallocating>
        (location, (objc_object*)newObj);
}

void objc_destroyWeak(id *location) {
    (void)storeWeak<DoHaveOld, DontHaveNew, DontCrashIfDeallocating>
        (location, nil);
}

/// 存储weak引用: newObj为SideTables的key, 存储的是location的地址
/// 当newObj为nil是销毁，location为对象的指针
static id storeWeak(id *location, objc_object *newObj) {
    assert(haveOld  ||  haveNew);
    if (!haveNew) assert(newObj == nil);

    Class previouslyInitializedClass = nil;
    // 之前location位置的值
    id oldObj;
    // oldObj的
    SideTable *oldTable;
    // newObj的
    SideTable *newTable;

    // Acquire locks for old and new values.
    // Order by lock address to prevent lock ordering problems.
    // Retry if the old value changes underneath us.
 retry:
    // 1.有old
    if (haveOld) {
        oldObj = *location; // 获取location指针保存的指针
        oldTable = &SideTables()[oldObj];
    } else {
        oldTable = nil;
    }
    // 2.有新的
    if (haveNew) {
        newTable = &SideTables()[newObj];
    } else {
        newTable = nil;
    }

    SideTable::lockTwo<haveOld, haveNew>(oldTable, newTable);

    // 异常情况 有旧的, 并且 oldObj != 当前的, 有问题
    if (haveOld  &&  *location != oldObj) {
        SideTable::unlockTwo<haveOld, haveNew>(oldTable, newTable);
        goto retry;
    }

    // 3.有新的 - 确保newObj的class初始化了
    // Prevent a deadlock between the weak reference machinery
    // and the +initialize machinery by ensuring that no
    // weakly-referenced object has an un-+initialized isa.
    if (haveNew  &&  newObj) {
        // 新的isa
        Class cls = newObj->getIsa();
        // 4.新的isa不为nil，并且no initialize -> 初始化class
        if (cls != previouslyInitializedClass && !((objc_class *)cls)->isInitialized())  {
            SideTable::unlockTwo<haveOld, haveNew>(oldTable, newTable);
            // 初始化class
            _class_initialize(_class_getNonMetaClass(cls, (id)newObj));

            // If this class is finished with +initialize then we're good.
            // If this class is still running +initialize on this thread
            // (i.e. +initialize called storeWeak on an instance of itself)
            // then we may proceed but it will appear initializing and
            // not yet initialized to the check above.
            // Instead set previouslyInitializedClass to recognize it on retry.
            previouslyInitializedClass = cls;

            goto retry;
        }
    }

    // 6.有old，remove 旧的 Clean up old value, if any.
    if (haveOld) {
        // 注销👻: __weak 修饰的指针变量已经指向过某对象, 需要把这个对象和此指针变量的关联断开
        weak_unregister_no_lock(&oldTable->weak_table, oldObj, location);
    }

    // 7.有新的
    if (haveNew) {
        // 注册👻
        newObj = (objc_object *)
            weak_register_no_lock(&newTable->weak_table, (id)newObj, location,
                                  crashIfDeallocating);
        // weak_register_no_lock returns nil if weak store should be rejected

        // 标记对象有weak引用
        if (newObj  &&  !newObj->isTaggedPointer()) {
            newObj->setWeaklyReferenced_nolock();
        }

        // 设置 __weak 修饰的指针变量的值为 newObj
        // Do not set *location anywhere else. That would introduce a race. 给location地址赋值👻, get ivar获取的就是*location的值
        *location = (id)newObj;
    }
    else {
        // No new value. The storage is not changed.
    }
    
    SideTable::unlockTwo<haveOld, haveNew>(oldTable, newTable);

    return (id)newObj;
}

id objc_loadWeak(id *location) {
    if (!*location) return nil;
    // 会把值注册到autorelease
    return objc_autorelease(objc_loadWeakRetained(location));
}

/// weak对象进行retained强引用
id objc_loadWeakRetained(id *location) {
    id obj;
    id result;
    Class cls;

    SideTable *table;
    
 retry:
    // 1.为nil
    obj = *location;
    if (!obj) return nil;
    // 2.tag pointer
    if (obj->isTaggedPointer()) return obj;
    
    table = &SideTables()[obj];
    
    table->lock();
    // 3.异常情况
    if (*location != obj) {
        table->unlock();
        goto retry;
    }
    
    result = obj;

    cls = obj->ISA();
    // 4.没有自定义的内存管理方法(retain、release..) 👻
    if (!cls->hasCustomRR()) {
        assert(cls->isInitialized());
        // retain对象, 如果为nil, result就是nil 👻
        if (!obj->rootTryRetain()) {
            result = nil;
        }
    }
    else {
        // 对象是否执行了initialize
        if (cls->isInitialized() || _thisThreadIsInitializingClass(cls)) {
            // retainWeakReference - 将对象retain
            BOOL (*tryRetain)(id, SEL) = (BOOL(*)(id, SEL))
                class_getMethodImplementation(cls, SEL_retainWeakReference);
            if ((IMP)tryRetain == _objc_msgForward) {
                result = nil;
            }
            else if (!(*tryRetain)(obj, SEL_retainWeakReference)) {
                result = nil;
            }
        }
        else {
            table->unlock();
            // 初始化class
            _class_initialize(cls);
            goto retry;
        }
    }
        
    table->unlock();
    return result;
}

struct weak_table_t {
    // 存储对象地址 和 __weak 修饰变量的 hash table
    weak_entry_t *weak_entries;
    // 存储的个数
    size_t    num_entries;
    // 表的size
    uintptr_t mask;
    // hash key 最大偏移值
    uintptr_t max_hash_displacement;
};

struct weak_entry_t {
    // 谁的weak属性/对象
    DisguisedPtr<objc_object> referent; // 弱引用对象, 比如: p1.weakObjc2 = person1; - 那么为person1, __weak NSObject *w1 = objc; - 为objc
    // 联合体, 每次只能用1个值
    union {
        // 这个是哈希表
        struct {
            // DisguisedPtr<objc_object *>   --->   objc_object **
            weak_referrer_t *referrers; // 比如: p1.weakObjc2 = person1 - 为p1.weakObjc2的地址, __weak NSObject *w1 = objc; - 为w1的地址
            uintptr_t        out_of_line_ness : 2;
            // 存储的个数
            uintptr_t        num_refs : PTR_MINUS_2;
            // 容量 - 1
            uintptr_t        mask;
            // 由于会存在哈希冲突, 允许最大哈希冲突的元素个数
            uintptr_t        max_hash_displacement;
        };
        // 不是out_of_line的时候的数据, 这个是线性存储
        // 它的大小固定死了就4个，超过了4个的话就用另一种方式即哈希表来存
        struct {
            // out_of_line_ness field is low bits of inline_referrers[1]
            weak_referrer_t  inline_referrers[WEAK_INLINE_COUNT];
        };
    };

    /// 用于判断是用的线性存储(inline_referrers)， 还是哈希表referrers
    /// true: 用referrers, false: inline_referrers
    bool out_of_line() {
        // referrers引用
        return (out_of_line_ness == REFERRERS_OUT_OF_LINE);
    }

    // copy
    weak_entry_t& operator=(const weak_entry_t& other) {
        memcpy(this, &other, sizeof(other));
        return *this;
    }

    /// 初始化newReferent对象的weak属性表, newReferrer添加进去
    weak_entry_t(objc_object *newReferent, objc_object **newReferrer)
        : referent(newReferent) {
            // 保存在第0个位置
        inline_referrers[0] = newReferrer;
        for (int i = 1; i < WEAK_INLINE_COUNT; i++) {
            // 其他位置清空
            inline_referrers[i] = nil;
        }
    }
};
```




