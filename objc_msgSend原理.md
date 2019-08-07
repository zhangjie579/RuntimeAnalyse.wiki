### objc_msgSend
* 源码是汇编
* 会通过`lookUpImpOrForward`去查找方法的imp
* 步骤
    * 取自己class的cache
    * 找自己class的方法列表
    * 遍历查找super的cache、方法列表
    * 执行resolveMethod, 包括类方法、对象方法
    * imp为`_objc_msgForward_impcache`(消息机制)
    * forwarding(这部分未开源)
    * `forwardingTargetForSelector`: 改变target
    * `methodSignatureForSelector`、`forwardInvocation` - 自己用invocation执行方法
    * `doesNotRecognizeSelector`
* forwarding 也存在对象方法类方法, + 为类方法, - 为对象方法 

### lookUpImpOrForward
* 在super中找到方法, 会缓存到当前的class
* 如果最后没找到imp, 则返回_objc_msgForward_impcache, 它表示走消息机制
```objc
/// 查找方法的imp
IMP lookUpImpOrForward(Class cls, SEL sel, id inst, 
                       bool initialize, bool cache, bool resolver) {
    IMP imp = nil;
    bool triedResolver = NO;

    // 1.从cache中找
    if (cache) {
        // 找到imp，直接返回
        // 实现为汇编, objc_msg_arm.s 323
        imp = cache_getImp(cls, sel);
        if (imp) return imp;
    }

    // 2.没初始化, 就初始化 - 合并方法、protocol、属性...
    if (!cls->isRealized()) {
        realizeClass(cls);
    }

    // 3.是否initialize
    if (initialize  &&  !cls->isInitialized()) {
        _class_initialize (_class_getNonMetaClass(cls, inst));
    }

retry: // 4.这是个标识符, 调用 goto retry 会走这

    // 4.1.获取class的cache
    imp = cache_getImp(cls, sel);
    // 去执行done
    if (imp) goto done;

    // 4.2.到这说明没找到cache

    // 4.3.查找自己class的方法列表
    {
        // 从方法列表查找method, 只是自己的, 不包括super
        Method meth = getMethodNoSuper_nolock(cls, sel);
        if (meth) {
            // 加入cache
            log_and_fill_cache(cls, meth->imp, sel, inst, cls);
            imp = meth->imp;
            goto done;
        }
    }

    // 4.4.super的方法列表
    {
        unsigned attempts = unreasonableClassCount();
        // 4.4.1.从class的继承关系内遍历, 获取imp，method
        for (Class curClass = cls->superclass;
             curClass != nil;
             curClass = curClass->superclass) {
            // Halt if there is a cycle in the superclass chain.
            
            // 4.4.2.只是为了控制循环的次数
            if (--attempts == 0) {
                _objc_fatal("Memory corruption in class list.");
            }
            
            // 4.4.3.super的cache
            imp = cache_getImp(curClass, sel);
            if (imp) {
                // 4.4.4.找到, 并且不是消息机制的imp
                if (imp != (IMP)_objc_msgForward_impcache) {
                    // 4.4.5.把方法缓存到cls(当前的class)
                    log_and_fill_cache(cls, imp, sel, inst, curClass);
                    // 结束
                    goto done;
                }
                else {
                    // 4.4.6.imp为消息机制, 跳出循环
                    break;
                }
            }
            
            // 4.4.7.到这说明没找到super的cache中没找到, 找super的方法列表
            Method meth = getMethodNoSuper_nolock(curClass, sel);
            if (meth) {
                // 缓存, 也是缓存到cls
                log_and_fill_cache(cls, meth->imp, sel, inst, curClass);
                imp = meth->imp;
                goto done;
            }
        }
    }

    // 4.5.到这来说明，只能走消息机制了

    // resolver是传入的参数
    // 上面triedResolver初始化为no
    if (resolver  &&  !triedResolver) {
        // 走resolveInstanceMethod方法
        _class_resolveMethod(cls, sel, inst);
        triedResolver = YES;
        goto retry;
    }

    // 4.6.缓存为消息机制
    imp = (IMP)_objc_msgForward_impcache;
    cache_fill(cls, sel, imp, inst);

 done:
    return imp;
}
```

### 辅助方法
```objc
/// 从方法列表查找method，no super, 不包括super
static method_t *getMethodNoSuper_nolock(Class cls, SEL sel) {
    // 从头开始遍历
    for (auto mlists = cls->data()->methods.beginLists(), 
              end = cls->data()->methods.endLists(); // 结束的标志
         mlists != end;
         ++mlists) {
        // 根据sel, 找func
        method_t *m = search_method_list(*mlists, sel);
        if (m) return m;
    }

    return nil;
}
```

resolveMethod方法的执行
```objc
/// 执行消息机制的resolveMethod方法, 有class方法，有instance方法
void _class_resolveMethod(Class cls, SEL sel, id inst) {
    // 1.不是元类
    if (!cls->isMetaClass()) {
        // try [cls resolveInstanceMethod:sel] 调用它
        _class_resolveInstanceMethod(cls, sel, inst);
    }
    // 2.是元类
    else {
        // try [nonMetaClass resolveClassMethod:sel] and [cls resolveInstanceMethod:sel]
        // 2.1.执行resolveClassMethod
        _class_resolveClassMethod(cls, sel, inst);
        // 如果imp为nil，执行, 如果上面在resolveClassMethod方法中找到了sel, 会缓存sel的imp, 这边没找到说明没执行sel, so 让它在走个resolveInstanceMethod
        if (!lookUpImpOrNil(cls, sel, inst, 
                            NO/*initialize*/, YES/*cache*/, NO/*resolver*/)) {
            _class_resolveInstanceMethod(cls, sel, inst);
        }
    }
}

/// 执行消息机制的resolveInstanceMethod方法
static void _class_resolveInstanceMethod(Class cls, SEL sel, id inst) {
    // 1.没找到resolveInstanceMethod的imp -> return
    if (!lookUpImpOrNil(cls->ISA(), SEL_resolveInstanceMethod, cls,
                         NO/*initialize*/, YES/*cache*/, NO/*resolver*/)) {
        return;
    }

    // 2.执行resolveInstanceMethod方法
    BOOL (*msg)(Class, SEL, SEL) = (typeof(msg))objc_msgSend;
    bool resolved = msg(cls, SEL_resolveInstanceMethod, sel);

    // 3.缓存sel
    IMP imp = lookUpImpOrNil(cls, sel, inst, 
                             NO/*initialize*/, YES/*cache*/, NO/*resolver*/);
}

/// 执行resolveClassMethod
static void _class_resolveClassMethod(Class cls, SEL sel, id inst) {
    assert(cls->isMetaClass());

    // 1.查找resolveClassMethod的imp
    if (!lookUpImpOrNil(cls, SEL_resolveClassMethod, inst,
                         NO/*initialize*/, YES/*cache*/, NO/*resolver*/)) {
        // Resolver not implemented.
        return;
    }

    // 2.找到 - 执行
    BOOL (*msg)(Class, SEL, SEL) = (typeof(msg))objc_msgSend;
    bool resolved = msg(_class_getNonMetaClass(cls, inst), 
                        SEL_resolveClassMethod, sel);

    // 3.缓存sel方法
    IMP imp = lookUpImpOrNil(cls, sel, inst, 
                             NO/*initialize*/, YES/*cache*/, NO/*resolver*/);
}
```


### cache缓存方法
```objc
static void log_and_fill_cache(Class cls, IMP imp, SEL sel, id receiver, Class implementer) {
    cache_fill (cls, sel, imp, receiver);
}

/// 缓存方法, 只与class有关
void cache_fill(Class cls, SEL sel, IMP imp, id receiver) {
    cache_fill_nolock(cls, sel, imp, receiver);
}

/// 缓存imp, 只与class有关
static void cache_fill_nolock(Class cls, SEL sel, IMP imp, id receiver) {
    // 1.class没初始化 - return
    if (!cls->isInitialized()) return;

    // 2.已经存在sel - return
    if (cache_getImp(cls, sel)) return;

    // 3.获取class的cache
    cache_t *cache = getCache(cls);
    // 获取sel -> key
    cache_key_t key = getKey(sel);

    // 4.获取已经存的数量newOccupied, cache的容量capacity
    // Use the cache as-is if it is less than 3/4 full
    mask_t newOccupied = cache->occupied() + 1;
    mask_t capacity = cache->capacity();
    // 5.是空的 -> 释放旧的，创建新的
    if (cache->isConstantEmptyCache()) {
        // Cache is read-only. Replace it.
        cache->reallocate(capacity, capacity ?: INIT_CACHE_SIZE);
    }
    else if (newOccupied <= capacity / 4 * 3) {
        // Cache is less than 3/4 full. Use it as-is.
    }
    // 6.count > capacity / 4 * 3 - 扩容
    else {
        cache->expand();
    }

    // 7.根据key -> 看cache中是否有了bucket_t
    bucket_t *bucket = cache->find(key, receiver);
    // 8.如果没有, 存的count + 1
    if (bucket->key() == 0) cache->incrementOccupied();
    // 9.更新key和imp
    bucket->set(key, imp);
}
```

### cache缓存中查找方法
```objc
/// cache中找方法, 与receiver无关
bucket_t * cache_t::find(cache_key_t k, id receiver) {
    bucket_t *b = buckets();
    mask_t m = mask();
    // 求哈希值
    // 由于是向后找空位解决哈希冲突的
    mask_t begin = cache_hash(k, m);
    mask_t i = begin;
    do {
        // 0: 说明结束了
        if (b[i].key() == 0  ||  b[i].key() == k) {
            return &b[i];
        }
        // 向后查找
    } while ((i = cache_next(i, m)) != begin);
}
```

