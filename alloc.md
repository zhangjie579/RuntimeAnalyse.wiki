## 问题
**1. cxx_destruct方法什么时候会生成❓**
* 只要有定义class的ivar/property, cxx_destruct方法就会生成(可以自己定义class通过生成c++中间代码/hopper反汇编可执行文件查看)
* 作用: 销毁对象属性

**2. 分配内存大小是多少❓**
* 最少16
* 16对齐 - libmaclloc 源码 , nano_malloc.c 中
* class_getInstanceSize: 创建一个实例对象，至少需要多少内存？
* malloc_size: 创建一个实例对象，实际上分配了多少内存

**3. isa说明**
* 采用的是联合体`union`
* 内存地址的字节位分别表示class的一些内容


## 逻辑说明
* 分配内存calloc
* 初始化isa


## 例子
```objc

@interface Test1 : NSObject

@property(nonatomic, strong)NSObject *objc1;
@property(nonatomic,   copy)NSString *str1;
@property(nonatomic, assign)NSInteger i1;

@property(nonatomic, weak)NSObject   *w1;
@property(nonatomic, weak)NSObject   *w2;

- (void)test1;
- (void)test2:(NSString *)str;
- (void)test3;

@end

/// 通过hopper反汇编查看
void -[Test1 .cxx_destruct](void * self, void * _cmd) {
    objc_destroyWeak(&self->_w2);
    objc_destroyWeak(&self->_w1);
    objc_storeStrong(&self->_str1, 0x0);
    objc_storeStrong(&self->_objc1, 0x0);
    return;
}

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

![](https://github.com/zhangjie579/RuntimeAnalyse/blob/master/img/test1_method_list.png)

## 源码

```objc
+ (id)alloc {
    return _objc_rootAlloc(self);
}

id _objc_rootAlloc(Class cls) {
    return callAlloc(cls, false/*checkNil*/, true/*allocWithZone*/);
}

static ALWAYS_INLINE id callAlloc(Class cls, bool checkNil, bool allocWithZone=false) {
    // 1.如果 (checkNil && !cls)，直接返回 nil
    if (slowpath(checkNil && !cls)) return nil;

#if __OBJC2__
    // 2.RW_HAS_DEFAULT_AWZ  当前的class/superclass是否有自定义的alloc/allocWithZone:
    if (fastpath(!cls->ISA()->hasCustomAWZ())) { // 没有
        // 3.查看一下类是否能快速分配内存
        if (fastpath(cls->canAllocFast())) { // 为false
            // 当前的class/superclass是否有c++析构函数
            bool dtor = cls->hasCxxDtor();
            id obj = (id)calloc(1, cls->bits.fastInstanceSize());
            if (slowpath(!obj)) return callBadAllocHandler(cls); // 返回错误
            obj->initInstanceIsa(cls, dtor);
            return obj;
        }
        else { // ✅
            id obj = class_createInstance(cls, 0);
            if (slowpath(!obj)) return callBadAllocHandler(cls);
            return obj;
        }
    }
#endif

    // 用allocWithZone
    if (allocWithZone) return [cls allocWithZone:nil];
    return [cls alloc];
}

id class_createInstance(Class cls, size_t extraBytes) {
    return _class_createInstanceFromZone(cls, extraBytes, nil);
}

// 分配内存，设置isa
static __attribute__((always_inline)) 
id _class_createInstanceFromZone(Class cls, size_t extraBytes, void *zone,
                              bool cxxConstruct = true, 
                              size_t *outAllocatedSize = nil) {
    if (!cls) return nil;

    assert(cls->isRealized());

    // 1.当前class或superclass有c++的初始化方法、析构方法
    bool hasCxxCtor = cls->hasCxxCtor();
    bool hasCxxDtor = cls->hasCxxDtor(); // 定义属性的话, 就会生成cxx_destruct函数, 用于析构属性
    // fast: 类是否用了是优化的isa, 存更多的数据
    bool fast = cls->canAllocNonpointer();

    // 2.计算对齐后需要分配的size
    //  class_ro_t 中有定义 instanceSize 
    size_t size = cls->instanceSize(extraBytes);
    if (outAllocatedSize) *outAllocatedSize = size;

    // 分配内存，设置isa
    id obj;
    if (!zone  &&  fast) { // ✅
        obj = (id)calloc(1, size);
        if (!obj) return nil;
        // 初始化isa
        obj->initInstanceIsa(cls, hasCxxDtor);
    } 
    else {
        if (zone) {
            obj = (id)malloc_zone_calloc ((malloc_zone_t *)zone, 1, size);
        } else {
            obj = (id)calloc(1, size);
        }
        if (!obj) return nil;

        // Use raw pointer isa on the assumption that they might be 
        // doing something weird with the zone or RR.
        obj->initIsa(cls);
    }

    // c++初始化方法
    if (cxxConstruct && hasCxxCtor) {
        // 初始化或者free objc
        obj = _objc_constructOrFree(obj, cls);
    }

    return obj;
}

inline void objc_object::initInstanceIsa(Class cls, bool hasCxxDtor) {
    assert(!cls->instancesRequireRawIsa());
    assert(hasCxxDtor == cls->hasCxxDtor());

    initIsa(cls, true, hasCxxDtor);
}

```

#### 初始化isa

```objc

union isa_t {
    Class cls;
    uintptr_t bits;
    struct {
        // 0.代表普通的指针，存储中class，meta-class对象的内存地址
        // 1.代表优化过，使用位域存储更多的信息
        uintptr_t nonpointer        : 1;
        // 是否有设置关联对象
        uintptr_t has_assoc         : 1;
        // 是否有c++的析构函数
        uintptr_t has_cxx_dtor      : 1;
        // 存储着class、meta-class对象的内存地址信息
        uintptr_t shiftcls          : 44; /*MACH_VM_MAX_ADDRESS 0x7fffffe00000*/
        // 用于在调试时分辨对象释放未完成初始化
        uintptr_t magic             : 6;
        // 是否有被弱引用指向过
        uintptr_t weakly_referenced : 1;
        // 是否正在销毁
        uintptr_t deallocating      : 1;
        // 引用计数器是否过大无法存储在isa中
        // 如果为1，那么引用计数会存储在一个叫side table的类的属性中
        uintptr_t has_sidetable_rc  : 1;
        // 里面存储的值是引用计数器 - 1
        uintptr_t extra_rc          : 8
    }
}

/// 初始化isa, alloc的时候调用
inline void objc_object::initIsa(Class cls, bool nonpointer, bool hasCxxDtor) {
    assert(!isTaggedPointer()); 
    
    if (!nonpointer) {
        // 赋值cls
        isa.cls = cls;
    } else {
        // 创建isa

        // 相当于new isa
        // 初始化的时候nonpointer就是1
        isa_t newisa(0);

        // 通过它获取class
        newisa.bits = ISA_MAGIC_VALUE;
        // 析构函数
        // isa.magic is part of ISA_MAGIC_VALUE
        // isa.nonpointer is part of ISA_MAGIC_VALUE
        newisa.has_cxx_dtor = hasCxxDtor;
        // 存储着class、meta-class对象的内存地址信息
        newisa.shiftcls = (uintptr_t)cls >> 3;

        isa = newisa;
    }
}
```

#### 分配内存大小

```objc
/// 8对齐, 最少16
/// CF calloc是16对齐
size_t instanceSize(size_t extraBytes) {
    size_t size = alignedInstanceSize() + extraBytes;
    // CF requires all objects be at least 16 bytes.
    if (size < 16) size = 16;
    return size;
}

uint32_t alignedInstanceSize() {
    return word_align(unalignedInstanceSize());
}

uint32_t unalignedInstanceSize() {
    assert(isRealized());
    return data()->ro->instanceSize;
}

/* 字节对齐：取 >= x的第1个8的倍数
 
 比如x = 21
 
 0001 0101 + 0000 0111 = 0001 1100
 0000 0111
 
 0001 1100 & 0111 1000 = 0001 1000 即24
 0111 1000
 */
static inline uint32_t word_align(uint32_t x) {
    return (x + WORD_MASK) & ~WORD_MASK;
}


/* 16字节对齐(calloc内存分配的方法)
 (size + NANO_REGIME_QUANTA_SIZE - 1) >> SHIFT_NANO_QUANTUM
 * (size + 16 - 1) / 16
 * (size - 1) / 16 + 1
 * size: 向上取16的倍数
 * pKey: (size - 1) / 16
 */
static MALLOC_INLINE size_t segregated_size_to_fit(nanozone_t *nanozone, size_t size, size_t *pKey) {
    size_t k, slot_bytes;

    if (0 == size) {
        size = NANO_REGIME_QUANTA_SIZE; // Historical behavior
    }
    k = (size + NANO_REGIME_QUANTA_SIZE - 1) >> SHIFT_NANO_QUANTUM; // round up and shift for number of quanta
    slot_bytes = k << SHIFT_NANO_QUANTUM;                            // multiply by power of two quanta size
    *pKey = k - 1;                                                    // Zero-based!

    return slot_bytes;
}
```



