## retain
1. taggedPointer是不会执行retain、release, 相当于常量, 是线程安全的
2. 正在deallocating再次retain是没用的, 不会执行retain
3. 优化isa的存储策略, 比如: x86的情况下
    * isa最后8位用于存储, 引用计数 - 1, 可以看出最多存 1 << 9 - 1 = 256 - 1
    * 每次先存到isa(值 + 1), 如果溢出的话, 拿出一半(128), 存到side table, 剩下的一半保存到isa⚠️
        * retain count = isa + side table + 1
        * 因为isa还剩下一半空位可以继续存，下次retain还是继续isa；然后满了又把一半丢到side table⚠️
            * 好处：性能好，isa指针操作只需要 +/- 内存地址，而side table要查表
4. side table 存的值: delta_rc << 2(相当于 * 4 )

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
1. 正在deallocating, 再次release❓
    * overrelease_error
2. 当引用计数减完了 -> 执行dealloc

```objc
- (oneway void)release {
    ((id)self)->rootRelease();
}

bool objc_object::rootRelease() {
    return rootRelease(true, false);
}

ALWAYS_INLINE bool objc_object::rootRelease(bool performDealloc, bool handleUnderflow) {
    // 1.是tagged pointer直接返回；简单的基本数据，比如1，@"a", @"1"
    if (isTaggedPointer()) return false;

    bool sideTableLocked = false;

    isa_t oldisa;
    isa_t newisa;

    // 2.isa的操作
 retry:
    do {
        oldisa = LoadExclusive(&isa.bits);
        newisa = oldisa;
        // 2.1.引用表属性 - 1
        if (slowpath(!newisa.nonpointer)) {
            ClearExclusive(&isa.bits);
            if (sideTableLocked) sidetable_unlock();
            return sidetable_release(performDealloc);
        }
        // 越界标记 don't check newisa.fast_rr; we already called any RR overrides
        uintptr_t carry;
        // 2.2.extra_rc -- isa管理的引用计数 - 1的属性 👻
        newisa.bits = subc(newisa.bits, RC_ONE, 0, &carry);
        if (slowpath(carry)) { // 2.3.越界了
            // don't ClearExclusive()
            goto underflow;
        }
    } while (slowpath(!StoreReleaseExclusive(&isa.bits,
                                             oldisa.bits, newisa.bits)));

    if (slowpath(sideTableLocked)) sidetable_unlock();
    return false;

    // 3.越界逻辑
 underflow:
    // newisa.extra_rc-- underflowed: borrow from side table or deallocate

    // 3.1.先将isa还原, 因为 newisa.extra_rc-- underflowed
    newisa = oldisa;

    // 3.2.是否有side table
    if (slowpath(newisa.has_sidetable_rc)) {
        // 3.2.1.不处理underflowed, 主动调一次处理underflowed
        if (!handleUnderflow) {
            ClearExclusive(&isa.bits);
            // 调用的是本方法
            return rootRelease_underflow(performDealloc);
        }

        // Transfer retain count from side table to inline storage. (将retain count从side table移入inline storage)

        if (!sideTableLocked) {
            ClearExclusive(&isa.bits);
            sidetable_lock();
            sideTableLocked = true;
            // Need to start over to avoid a race against
            // the nonpointer -> raw pointer transition.
            goto retry;
        }

        // 3.2.2.Try to remove some retain counts from the side table.(尝试从side table 移除)
        size_t borrowed = sidetable_subExtraRC_nolock(RC_HALF);

        // To avoid races, has_sidetable_rc must remain set
        // even if the side table count is now zero.

        if (borrowed > 0) { // 正常从side table减
            // Side table retain count decreased.
            // Try to add them to the inline count.
            // 3.2.3.isa中剩下 1000 0000
            newisa.extra_rc = borrowed - 1;  // redo the original decrement too
            bool stored = StoreReleaseExclusive(&isa.bits,
                                                oldisa.bits, newisa.bits);
            if (!stored) { // 更新isa失败 - 手动更新isa
                // Inline update failed.
                // Try it again right now. This prevents livelock on LL/SC
                // architectures where the side table access itself may have
                // dropped the reservation.
                isa_t oldisa2 = LoadExclusive(&isa.bits);
                isa_t newisa2 = oldisa2;
                if (newisa2.nonpointer) {
                    uintptr_t overflow;
                    newisa2.bits =
                        addc(newisa2.bits, RC_ONE * (borrowed-1), 0, &overflow);
                    if (!overflow) {
                        stored = StoreReleaseExclusive(&isa.bits, oldisa2.bits,
                                                       newisa2.bits);
                    }
                }
            }

            if (!stored) { // 还是失败了, 加到side table去
                // Inline update failed.
                // Put the retains back in the side table.
                sidetable_addExtraRC_nolock(borrowed);
                goto retry;
            }

            // Decrement successful after borrowing from side table.
            // This decrement cannot be the deallocating decrement - the side
            // table lock and has_sidetable_rc bit ensure that if everyone
            // else tried to -release while we worked, the last one would block.
            sidetable_unlock();
            return false;
        }
        else {
            // Side table is empty after all. Fall-through to the dealloc path. (Side table空了)
        }
    }

    // 3.3.Really deallocate. (因为isa减完了, 又没有side table, 说明retain count = 0), 先判断释放正在deallocating

    if (slowpath(newisa.deallocating)) {
        ClearExclusive(&isa.bits);
        if (sideTableLocked) sidetable_unlock();
        return overrelease_error();
        // does not actually return
    }
    
    // 3.4.标记位deallocating
    newisa.deallocating = true;
    if (!StoreExclusive(&isa.bits, oldisa.bits, newisa.bits)) goto retry;

    if (slowpath(sideTableLocked)) sidetable_unlock();

    __sync_synchronize();
    // 3.5.执行dealloc方法
    if (performDealloc) {
        ((void(*)(objc_object *, SEL))objc_msgSend)(this, SEL_dealloc);
    }
    return true;
}

/// side table 引用计数 -
size_t objc_object::sidetable_subExtraRC_nolock(size_t delta_rc) {
    assert(isa.nonpointer);
    SideTable& table = SideTables()[this];

    RefcountMap::iterator it = table.refcnts.find(this);
    
    // 1.没了
    if (it == table.refcnts.end()  ||  it->second == 0) {
        // Side table retain count is zero. Can't borrow.
        return 0;
    }
    size_t oldRefcnt = it->second;

    // isa-side bits should not be set here
    assert((oldRefcnt & SIDE_TABLE_DEALLOCATING) == 0);
    assert((oldRefcnt & SIDE_TABLE_WEAKLY_REFERENCED) == 0);

    // 2.因为 + 的时候, << SIDE_TABLE_RC_SHIFT, 所以 - 的时候也要
    size_t newRefcnt = oldRefcnt - (delta_rc << SIDE_TABLE_RC_SHIFT);
    assert(oldRefcnt > newRefcnt);  // shouldn't underflow
    it->second = newRefcnt; // 更新reference count
    return delta_rc;
}

```

## retainCount

```objc
inline uintptr_t objc_object::rootRetainCount() {
    // 1.isTaggedPointer
    if (isTaggedPointer()) return (uintptr_t)this;

    sidetable_lock();
    isa_t bits = LoadExclusive(&isa.bits);
    ClearExclusive(&isa.bits);
    // 2.isa优化的情况
    if (bits.nonpointer) {
        // 为 1 + count
        uintptr_t rc = 1 + bits.extra_rc;
        if (bits.has_sidetable_rc) {
            rc += sidetable_getExtraRC_nolock();
        }
        sidetable_unlock();
        return rc;
    }

    sidetable_unlock();
    // 3.table情况
    return sidetable_retainCount();
}

size_t objc_object::sidetable_getExtraRC_nolock() {
    assert(isa.nonpointer);
    SideTable& table = SideTables()[this];
    RefcountMap::iterator it = table.refcnts.find(this);
    if (it == table.refcnts.end()) return 0; // 没有找到
    else return it->second >> SIDE_TABLE_RC_SHIFT; // 右移2位, 添加的时候左移了2位
}

uintptr_t objc_object::sidetable_retainCount() {
    // 1.table
    SideTable& table = SideTables()[this];

    // 2.默认为1
    size_t refcnt_result = 1;
    
    table.lock();
    // 3.找出
    RefcountMap::iterator it = table.refcnts.find(this);
    if (it != table.refcnts.end()) {
        // this is valid for SIDE_TABLE_RC_PINNED too
        // 1 +
        refcnt_result += it->second >> SIDE_TABLE_RC_SHIFT;
    }
    table.unlock();
    return refcnt_result;
}

```



