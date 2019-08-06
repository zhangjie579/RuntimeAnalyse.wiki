## weak
* weak_table_t 保存在objc_class内一份管理对象的weak引用, 为哈希表
    * 哈希值是根据存储对象object来获取的
    * 哈希冲突：向下找到空位插入的方式解决
* weak_entry_t 保存对象的weak属性, 分2种存储方式(用线性存储, 哈希表存)
    * 线性存储：遍历查找
        * 当找不到空位的时候，转为哈希表存储
    * 哈希表存：以要存对象的referrer求哈希
* 数据存的超过 3 / 4 就扩容，扩容需要把数据重写添加到新的哈希表

### objc_storeWeak

* 把第一个入参的变量地址注册到weak表中，然后根据第二个入参来决定是否移除
* 如果第二个参数为0，那么就把__weak变量从weak表中删除记录，并从引用计数表中删除对应的键值记录
   * so如果__weak引用的原对象如果被释放了，那么对应的__weak对象就会被指为nil
```objc
id obj ;
// 会把传入的object变成0或者nil，然后执行objc_storeWeak函数
objc_initWeak(&obj,strongObj);
// 也是会去调用objc_storeWeak函数。objc_initWeak和objc_destroyWeak函数都会去调用objc_storeWeak函数
// 唯一不同的是调用的入参不同，一个是value，一个是nil, value是strongObj
objc_destoryWeak(&obj);
```
```objc
// 当newObj为nil是销毁，location为对象的指针
static id storeWeak(id *location, objc_object *newObj) {
    Class previouslyInitializedClass = nil;
    SideTable *oldTable;
    SideTable *newTable;

    // 1.有old
    if (haveOld) {
        oldObj = *location;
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

    // 3.有新的
    if (haveNew && newObj) {
        // 新的isa
        Class cls = newObj->getIsa();
        // 4.新的isa不为nil，并且no initialize
        if (cls != previouslyInitializedClass  && !((objc_class *)cls)->isInitialized()) {
            // 初始化class
            _class_initialize(_class_getNonMetaClass(cls, (id)newObj));
            previouslyInitializedClass = cls;
        }
    }
    if (haveOld) {
        // 注销
        weak_unregister_no_lock(&oldTable->weak_table, oldObj, location);
    }
    if (haveNew) {
        // 添加到weak表中
        newObj = (objc_object *)weak_register_no_lock(&newTable->weak_table, (id)newObj, location, crashIfDeallocating);
    }
}
```
### 弱引用表, 哈希表
* 通过求出哈希值来找到weak_entries[index].referent, 这就是referent对象的弱引用表
* weak_entry_t又分2种情况存储out_of_line: true哈希存储referrers, false线性存储inline_referrers
```objc
/// 引用表, 为全局对象
struct SideTable {
    // 锁
    spinlock_t slock;
    // 存放强
    RefcountMap refcnts;
    // 弱表
    weak_table_t weak_table;
}

struct weak_table_t {
    // 存储的weak
    weak_entry_t *weak_entries;
    // 存储的个数
    size_t    num_entries;
    // 表的size
    uintptr_t mask;
    uintptr_t max_hash_displacement;
};

/// 弱引用element, 分2种存储方式(用线性存储, 哈希表存)👍
struct weak_entry_t {
    // 谁的weak属性
    DisguisedPtr<objc_object> referent;
    // 联合体, 每次只能用1个值, 所占内存为最大对象的内存
    union {
        // 这个是哈希表
        struct {
            // DisguisedPtr<objc_object *>
            weak_referrer_t *referrers;
            uintptr_t        out_of_line_ness : 2;
            // 存储的个数
            uintptr_t        num_refs : PTR_MINUS_2;
            uintptr_t        mask;
            uintptr_t        max_hash_displacement;
        };
        // 不是out_of_line的时候的数据, 这个是线性存储
        struct {
            weak_referrer_t  inline_referrers[WEAK_INLINE_COUNT];
        };
    };
    /// 用于判断是用的线性存储(inline_referrers)， 还是哈希表referrers
    /// true: 用referrers, false: inline_referrers
    bool out_of_line() {
        // referrers引用
        return (out_of_line_ness == REFERRERS_OUT_OF_LINE);
    }

    /// 初始化newReferent对象的weak属性表, newReferrer添加进去
    weak_entry_t(objc_object *newReferent, objc_object **newReferrer)
        : referent(newReferent) {
        // 只有第1个有值，其他的全为nil, 而且它用的是线性表
        inline_referrers[0] = newReferrer;
        for (int i = 1; i < WEAK_INLINE_COUNT; i++) {
            inline_referrers[i] = nil;
        }
    }
};

/// referent_id对象添加referrer_id弱引用属性到它的weak表
id weak_register_no_lock(weak_table_t *weak_table, id referent, 
                         id *referrer, bool crashIfDeallocating);

/// 移除referent_id对象的weak表中的referrer_id数据
void weak_unregister_no_lock(weak_table_t *weak_table, id referent, id *referrer);

/// referent_id对象是否有weak属性表
bool weak_is_registered_no_lock(weak_table_t *weak_table, id referent);

/// 会在weak_table中，清空引用计数表并清除弱引用表，将所有weak引用指nil
void weak_clear_no_lock(weak_table_t *weak_table, id referent);
```

### 方法实现
referent_id对象添加referrer_id弱引用属性到它的weak表
```objc 
/** referent_id对象添加referrer_id弱引用属性到它的weak表
 * @param weak_table 全局的weak引用表
 * @param referent referent对象的weak表
 * @param referrer  要清除的weak表中的数据
 */
id weak_register_no_lock(weak_table_t *weak_table,
                      // referent对象的weak表
                      id referent_id,
                      // 要清除的weak表中的数据
                      id *referrer_id,
                      // 正在dealloc, crash
                      bool crashIfDeallocating) {
    // referent对象的weak表
    objc_object *referent = (objc_object *)referent_id;
    // weak表中的数据
    objc_object **referrer = (objc_object **)referrer_id;
    // 1.没有对象、是tag pointer, 直接返回
    if (!referent || referent->isTaggedPointer()) return referent_id;
    // 2.确定是否正在dealloc
    bool deallocating;
    if (!referent->ISA()->hasCustomRR()) {
        deallocating = referent->rootIsDeallocating();
    }
    else {
        BOOL (*allowsWeakReference)(objc_object *, SEL) = 
            (BOOL(*)(objc_object *, SEL))
            object_getMethodImplementation((id)referent, 
                                           SEL_allowsWeakReference);
        if ((IMP)allowsWeakReference == _objc_msgForward) {
            return nil;
        }
        deallocating =
            ! (*allowsWeakReference)(referent, SEL_allowsWeakReference);
    }
    // 3.如果正在dealloc
    if (deallocating) {
        if (crashIfDeallocating) {
            _objc_fatal
        } else {
            return nil;
        }
    }
    // 4.找出referent的weak属性表, 把referrer插入
    // now remember it and where it is being stored
    weak_entry_t *entry;
    if ((entry = weak_entry_for_referent(weak_table, referent))) {
        append_referrer(entry, referrer);
    } 
    else {
        // 5.没找到referent对象的weak属性表
        
        // 初始化weak属性表
        weak_entry_t new_entry(referent, referrer);
        // 确保table的容量capacity
        weak_grow_maybe(weak_table);
        // 插入全局管理的weak table
        weak_entry_insert(weak_table, &new_entry);
    }

    return referent_id;
}
```
移除referent_id对象的weak表中的referrer_id数据
```objc
/** 移除referent_id对象的weak表中的referrer_id数据
 * @param weak_table The global weak table.
 * @param referent The object. referent对象的weak表
 * @param referrer The weak reference. 要清除的weak表中的数据
 */
// weak_unregister_no_lock(&oldTable->weak_table, oldObj, location);
void weak_unregister_no_lock(weak_table_t *weak_table,
                        // referent对象的weak表
                        id referent_id,
                        // 要清除的weak表中的数据
                        id *referrer_id) {
    // referent对象的weak表
    objc_object *referent = (objc_object *)referent_id;
    // 要清除的weak表中的数据
    objc_object **referrer = (objc_object **)referrer_id;
    weak_entry_t *entry;
    if (!referent) return;

    // 1.找到referent_id对应的weak表
    if ((entry = weak_entry_for_referent(weak_table, referent))) {
        // 2.从weak表中移除referrer_id
        remove_referrer(entry, referrer);
        
        // 3.看看weak表是不是empty
        bool empty = true;
        
        // 3.1.为哈希存储
        if (entry->out_of_line()  &&  entry->num_refs != 0) {
            empty = false;
        }
        else {
            // 3.2.为线性存储 - inline_referrers
            for (size_t i = 0; i < WEAK_INLINE_COUNT; i++) {
                if (entry->inline_referrers[i]) {
                    empty = false; 
                    break;
                }
            }
        }
        // 4.如果对象的weak表为空, 就从全局的弱引用哈希表中移除它
        if (empty) {
            weak_entry_remove(weak_table, entry);
        }
    }
}
```

找到第1个: weak_table->weak_entries[index].referent == referent, 即找到referent对象的弱引用表数
* 先根据referent对象求出存储weak哈希表的哈希值
* 由于解决哈希冲突是: 向后找空位, so就向后找到weak表的对象是referent
```objc
static weak_entry_t *weak_entry_for_referent(weak_table_t *weak_table, objc_object *referent) {
    // 1.空表
    weak_entry_t *weak_entries = weak_table->weak_entries;
    if (!weak_entries) return nil;
    // 2.获取index
    size_t begin = hash_pointer(referent) & weak_table->mask;
    size_t index = begin;
    size_t hash_displacement = 0;
    
    // 3.找到第1个weak_entries[index].referent == referent
    // 先根据referent对象求出存储weak哈希表的哈希值
    // 由于解决哈希冲突是: 向后找空位, so就向后找到weak表的对象是referent
    while (weak_table->weak_entries[index].referent != referent) {
        // 3.1.更新index
        index = (index+1) & weak_table->mask;
        // 3.2.weak table错误, 就说明没找到
        if (index == begin) bad_weak_table(weak_table->weak_entries);
        hash_displacement++;
        // 3.3.比最大的个数还大
        if (hash_displacement > weak_table->max_hash_displacement) {
            return nil;
        }
    }
    
    // 4.说明找到
    return &weak_table->weak_entries[index];
}
```
weak_clear_no_lock - 会在weak_table中，清空引用计数表并清除弱引用表，将所有weak引用指nil
```objc
/** 会在weak_table中，清空引用计数表并清除弱引用表，将所有weak引用指nil
 * @param weak_table 全局的弱引用哈希表
 * @param referent The object being deallocated. 需要清除weak属性表的对象
 */
void weak_clear_no_lock(weak_table_t *weak_table, id referent_id) {
    // 1.objc_object需要清除weak属性表的对象
    objc_object *referent = (objc_object *)referent_id;

    // 2.从weak_table_t中找到对象的弱引用属性表
    weak_entry_t *entry = weak_entry_for_referent(weak_table, referent);

    // 3.获取weak引用数据，因为分2种情况存储：线性表、哈希表
    weak_referrer_t *referrers;
    size_t count;
    
    // 4.out_of_line是用哈希表的方式存储, 在referrers中
    if (entry->out_of_line()) {
        referrers = entry->referrers;
        count = TABLE_SIZE(entry);
    }
    // 4.2.用线性存储, 在inline_referrers
    else {
        referrers = entry->inline_referrers;
        count = WEAK_INLINE_COUNT;
    }
    
    // 5.遍历weak引用，找到 == 自己的设置为nil
    for (size_t i = 0; i < count; ++i) {
        objc_object **referrer = referrers[i];
        if (referrer) {
            // 找到 == referent_id的引用
            if (*referrer == referent) {
                *referrer = nil;
            }
        }
    }
    
    // 3.移除weak引用数据
    weak_entry_remove(weak_table, entry);
}
```
从全局的weak_table哈希表中移除, 某个对象的weak哈希表
```
static void weak_entry_remove(weak_table_t *weak_table, weak_entry_t *entry) {
    // 1.哈希存储, 释放entry的哈希表
    if (entry->out_of_line()) free(entry->referrers);
    // 2.清空entry
    bzero(entry, sizeof(*entry));

    // 3.数量 - 1
    weak_table->num_entries--;

    // 4.重置capacity
    weak_compact_maybe(weak_table);
}
```

referent_id对象是否有weak属性表
```objc
bool weak_is_registered_no_lock(weak_table_t *weak_table, id referent_id) {
    return weak_entry_for_referent(weak_table, (objc_object *)referent_id);
}
```

### weak_entry_t中添加删除weak引用数据
```objc
static void append_referrer(weak_entry_t *entry, objc_object **new_referrer) {
    // 0.不是out_of_line, 即是线性存储
    if (!entry->out_of_line()) {
        // 1.找到inline_referrers空位插入
        for (size_t i = 0; i < WEAK_INLINE_COUNT; i++) {
            if (entry->inline_referrers[i] == nil) {
                entry->inline_referrers[i] = new_referrer;
                return;
            }
        }

        // 2.没找到空位插入, 用更新存储方式out_of_line_ness, 用referrers存
        
        // 重写分配内存, 插入值, new_referrers为保存的inline_referrers数据
        weak_referrer_t *new_referrers = (weak_referrer_t *)
            calloc(WEAK_INLINE_COUNT, sizeof(weak_referrer_t));
        for (size_t i = 0; i < WEAK_INLINE_COUNT; i++) {
            new_referrers[i] = entry->inline_referrers[i];
        }
        
        // 把new_referrers赋值给referrers
        entry->referrers = new_referrers;
        entry->num_refs = WEAK_INLINE_COUNT;
        // 更新存储方式
        entry->out_of_line_ness = REFERRERS_OUT_OF_LINE;
        entry->mask = WEAK_INLINE_COUNT-1;
        entry->max_hash_displacement = 0;
    }

    // 3.扩容, 并把new_referrer插入entry
    if (entry->num_refs >= TABLE_SIZE(entry) * 3/4) {
        return grow_refs_and_insert(entry, new_referrer);
    }

    // 4.容量合适, 不需要扩容, 找到插入的位置, 即 entry->referrers[index] == nil
    size_t begin = w_hash_pointer(new_referrer) & (entry->mask);
    size_t index = begin;
    // 哈希位移
    size_t hash_displacement = 0;
    while (entry->referrers[index] != nil) {
        hash_displacement++;
        // 求哈希
        index = (index+1) & entry->mask;
        // 说明没找到
        if (index == begin) bad_weak_table(entry);
    }
    // 5.哈希位移过大
    if (hash_displacement > entry->max_hash_displacement) {
        entry->max_hash_displacement = hash_displacement;
    }
    // 6.存新值
    weak_referrer_t &ref = entry->referrers[index];
    ref = new_referrer;
    entry->num_refs++;
```
```objc
/// 删除
static void remove_referrer(weak_entry_t *entry, objc_object **old_referrer) {
    // 1.不是out_of_line的情况, 用inline_referrers
    if (!entry->out_of_line()) {
        // 顺序查找 ==, 就清空
        for (size_t i = 0; i < WEAK_INLINE_COUNT; i++) {
            if (entry->inline_referrers[i] == old_referrer) {
                entry->inline_referrers[i] = nil;
                return;
            }
        }
        // 没找到, ❌
        _objc_inform;
        objc_weak_error();
        return;
    }

    // 2.out_of_line的情况 - 从referrers中查找, 这是哈希表
    
    size_t begin = w_hash_pointer(old_referrer) & (entry->mask);
    size_t index = begin;
    // 哈希位移
    size_t hash_displacement = 0;
    // 3.找到需要删除的old_referrer weak对象
    while (entry->referrers[index] != old_referrer) {
        // 3.1.求哈希值
        index = (index+1) & entry->mask;
        // 3.2.到最后都没找到
        if (index == begin) bad_weak_table(entry);
        hash_displacement++;
        // 3.3.过大, 就报错
        if (hash_displacement > entry->max_hash_displacement) {
            _objc_inform;
            objc_weak_error();
            return;
        }
    }
    // 4.找到就清空
    entry->referrers[index] = nil;
    entry->num_refs--;
```





