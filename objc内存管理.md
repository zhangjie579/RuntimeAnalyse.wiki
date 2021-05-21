## retain
1. 正在deallocating再次retain是没用的, 不会执行retain
2. 优化isa的存储策略, 比如: x86的情况下
     * isa最后8位用于存储, 引用计数 - 1, 可以看出最多存 1 << 9 - 1 = 256 - 1
     * 每次先存到isa(值 + 1), 如果溢出的话, 拿出一半(128), 存到side table, 剩下的一半保存到isa
        * retain count = isa + side table + 1
3. side table 存的值: delta_rc << 2(相当于 * 4 )
4. taggedPointer是不会执行retain、release, 相当于常量, 是线程安全的

```objc
id objc_retain(id obj) {
    // 1.没值
    if (!obj) return obj;
    // 2.tag pointer
    if (obj->isTaggedPointer()) return obj;
    // 3.retain
    return obj->retain();
}

inline id objc_object::retain() {
    return rootRetain();
}

id objc_object::rootRetain() {
    return rootRetain(false, false);
}

/// 引用计数 + 1
/// handleOverflow: 是否处理isa extra_rc引用计数溢出
ALWAYS_INLINE id objc_object::rootRetain(bool tryRetain, bool handleOverflow) {
    if (isTaggedPointer()) return (id)this;
    
    bool sideTableLocked = false;
    bool transcribeToSideTable = false;

    isa_t oldisa;
    isa_t newisa;

    do {
        transcribeToSideTable = false;
        oldisa = LoadExclusive(&isa.bits);
        newisa = oldisa;
        // 1.newisa.nonpointer = 1 没有优化isa, 用引用表的数据 + 1
        if (slowpath(!newisa.nonpointer)) {
            ClearExclusive(&isa.bits);
            if (!tryRetain && sideTableLocked) sidetable_unlock();
            if (tryRetain) return sidetable_tryRetain() ? (id)this : nil;
            else return sidetable_retain();
        }
        
        // 2.正在deallocating ⚠️ don't check newisa.fast_rr; we already called any RR overrides
        if (slowpath(tryRetain && newisa.deallocating)) {
            ClearExclusive(&isa.bits);
            if (!tryRetain && sideTableLocked) sidetable_unlock();
            return nil;
        }
        uintptr_t carry; // 溢出
        // 3.isa存储引用计数, extra_rc++ 引用计数的值 + 1 (一般是这种情况👻)
        // 通过isa的内存地址查看, 可以看到每次retain是 + 1
        // isa用8位来存储, so最多是 1 << 9 - 1 = 256 - 1
        newisa.bits = addc(newisa.bits, RC_ONE, 0, &carry);
        
        // 4.溢出的处理: 存一半, 再把128加入到side table
        if (slowpath(carry)) {
            // newisa.extra_rc++ overflowed (extra_rc溢出了)
            if (!handleOverflow) {
                ClearExclusive(&isa.bits);
                return rootRetain_overflow(tryRetain);
            }
            // Leave half of the retain counts inline and
            // prepare to copy the other half to the side table.
            if (!tryRetain && !sideTableLocked) sidetable_lock();
            sideTableLocked = true;
            transcribeToSideTable = true;
            newisa.extra_rc = RC_HALF; // 128
            newisa.has_sidetable_rc = true;
        }
    } while (slowpath(!StoreExclusive(&isa.bits, oldisa.bits, newisa.bits)));

    // 5.溢出 -> 将一半引用计数存到side table
    if (slowpath(transcribeToSideTable)) {
        // Copy the other half of the retain counts to the side table. (拷贝其他一半的引用计数到side table)
        sidetable_addExtraRC_nolock(RC_HALF);
    }

    if (slowpath(!tryRetain && sideTableLocked)) sidetable_unlock();
    return (id)this;
}

bool objc_object::sidetable_addExtraRC_nolock(size_t delta_rc) {
    assert(isa.nonpointer);
    SideTable& table = SideTables()[this];

    size_t& refcntStorage = table.refcnts[this];
    size_t oldRefcnt = refcntStorage;
    // isa-side bits should not be set here
    assert((oldRefcnt & SIDE_TABLE_DEALLOCATING) == 0);
    assert((oldRefcnt & SIDE_TABLE_WEAKLY_REFERENCED) == 0);

    // pinned
    if (oldRefcnt & SIDE_TABLE_RC_PINNED) return true;

    uintptr_t carry;
    // oldRefcnt + delta_rc << 2
    size_t newRefcnt = addc(oldRefcnt, delta_rc << SIDE_TABLE_RC_SHIFT, 0, &carry);
    if (carry) { // 越界
        refcntStorage =
            SIDE_TABLE_RC_PINNED | (oldRefcnt & SIDE_TABLE_FLAG_MASK);
        return true;
    }
    else {
        refcntStorage = newRefcnt;
        return false;
    }
}
```

## release

