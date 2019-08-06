### NSObject中dealloc的实现
```objc
- (void)dealloc {
    _objc_rootDealloc(self);
}
```

```objc
inline void objc_object::rootDealloc() {
    object_dispose((id)this);
}

id object_dispose(id obj) {
    objc_destructInstance(obj);    
    free(obj);
    return nil;
}

void *objc_destructInstance(id obj) {
    if (obj) {
        // 判断是否有oc或c++的析构函数
        bool cxx = obj->hasCxxDtor();
        // 是否有关联对象
        bool assoc = obj->hasAssociatedObjects();

        // 1.对当前对象进行析构
        if (cxx) object_cxxDestruct(obj);
        // 2.移除所有关联对象，例如把weak指针置nil
        if (assoc) _object_remove_assocations(obj);
        // 3.清空weak对象
        obj->clearDeallocating();
    }
    return obj;
}
```

### 清空弱引用表
```objc
/// 清空weak引用表
/// sidetable_clearDeallocating与clearDeallocating_slow, 都是走的weak_clear_no_lock来清理
inline void objc_object::clearDeallocating() {
    // 判断该对象的引用计数是否过大, 只是存放class、meta class的指针
    if (slowpath(!isa.nonpointer)) {
        // 清空弱引用 
        sidetable_clearDeallocating();
    }
    // weakly_referenced代表对象被指向或者曾经指向一个 ARC 的弱变量。has_sidetable_rc判断该对象的引用计数是否过大
    else if (slowpath(isa.weakly_referenced  ||  isa.has_sidetable_rc)) {
        clearDeallocating_slow();
    }
}

/// 弱引用清空
void objc_object::sidetable_clearDeallocating() {
    // 1.获取weak table
    SideTable& table = SideTables()[this];

    // 2.获取强table的遍历器
    RefcountMap::iterator it = table.refcnts.find(this);
    // 3.不等于end, 说明有值
    if (it != table.refcnts.end()) {
        // 4.iterator first: key, second: value
        // 说明值是弱引用
        if (it->second & SIDE_TABLE_WEAKLY_REFERENCED) {
            // 清理 - 会在weak原理中说明
            weak_clear_no_lock(&table.weak_table, (id)this);
        }
        // 移除it
        table.refcnts.erase(it);
    }
}
```
### 移除管理类型
```objc
/// 移除object的所有关联类型对象
/// AssociationsManager(全局管理关联类型的manager) -> AssociationsHashMap(哈希表, 根据object可以找到object的关联类型) -> ObjectAssociationMap(哈希表, 存储这关联类型, 根据key查找) -> ObjcAssociation(关联类型对象)
void _object_remove_assocations(id object) {
    // 相当于iOS的array 可自动扩容, 顺序存储结构
    vector< ObjcAssociation,ObjcAllocator<ObjcAssociation> > elements;
    {
        // 1.AssociationsManager
        AssociationsManager manager;
        // 2.从manager找到AssociationsHashMap
        AssociationsHashMap &associations(manager.associations());
        if (associations.size() == 0) return;
        
        // 3.以object为key，从AssociationsHashMap找到它存的关联对象的哈希表AssociationsHashMap
        disguised_ptr_t disguised_object = DISGUISE(object);
        
        // 迭代器
        AssociationsHashMap::iterator i = associations.find(disguised_object);
        // 4.说明不为空
        if (i != associations.end()) {
            // 它里面保存着ObjcAssociation
            ObjectAssociationMap *refs = i->second;
            // 5.遍历, 把object的关联对象添加到vector
            for (ObjectAssociationMap::iterator j = refs->begin(), end = refs->end(); j != end; ++j) {
                // iterator.second为value
                elements.push_back(j->second);
            }
            // 6.从AssociationsHashMap哈希表中移除object的表ObjectAssociationMap
            delete refs;
            associations.erase(i);
        }
    }
    // 7.ReleaseValue(): 相当于oc的block, 从头到尾遍历elements执行ReleaseValue
    // 等价于 for_each(elements.begin(), elements.end(), [](ObjcAssociation &association) { });
    for_each(elements.begin(), elements.end(), ReleaseValue());
}

/// 释放
struct ReleaseValue {
    void operator() (ObjcAssociation &association) {
        // 值、策略
        releaseValue(association.value(), association.policy());
    }
};

/// 释放value, strong的话release
static void releaseValue(id value, uintptr_t policy) {
    // 策略为retain, 就调用release
    if (policy & OBJC_ASSOCIATION_SETTER_RETAIN) {
        return objc_release(value);
    }
}

```



