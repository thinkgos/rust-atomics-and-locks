# 第4章 构建我们自己的自旋锁

锁住一个普通的互斥锁(见第1章的"加锁: 互斥锁与读写锁"一节)时, 如果该互斥锁已经被锁住, 你的线程就会进入睡眠. 这样在等待锁被释放的过程中就不会浪费资源. 如果一把锁每次只会被持有极短的时间, 而且锁住它的线程可以在不同的处理器核心上并行运行, 那么让这些线程反复尝试加锁而不真正进入睡眠可能会更好.

自旋锁(spin lock)就是这样一种互斥锁. 尝试锁住一个已经被锁住的互斥锁会导致忙循环(busy-looping), 也就是自旋(spinning): 一遍又一遍地反复尝试, 直到最终成功. 这会浪费处理器周期, 但有时能带来更低的加锁延迟.

> 注意: 许多真实世界中的互斥锁实现(包括某些平台上的`std::sync::Mutex`)在请求操作系统让线程睡眠之前, 会短暂地表现得像自旋锁. 这是试图兼得两种方式之长, 不过这种行为是否有益完全取决于具体的使用场景.

在本章中, 我们将构建自己的`SpinLock`类型, 运用我们在第2章和第3章中学到的知识, 并看看如何利用Rust的类型系统为`SpinLock`的使用者提供一个安全且有用的接口.

## 最小实现(A Minimal Implementation)

让我们从头实现这样一个自旋锁. 最精简的版本非常简单, 如下所示:

```rust
pub struct SpinLock {
    locked: AtomicBool,
}
```

我们只需要一个布尔值来表明它是否被锁住. 我们使用原子布尔值, 因为我们希望不止一个线程能够同时与它交互.

接下来我们只需要一个构造函数, 以及`lock`和`unlock`方法:

```rust
impl SpinLock {
    pub const fn new() -> Self {
        Self { locked: AtomicBool::new(false) }
    }

    pub fn lock(&self) {
        while self.locked.swap(true, Acquire) {
            std::hint::spin_loop();
        }
    }

    pub fn unlock(&self) {
        self.locked.store(false, Release);
    }
}
```

`locked`布尔值初始为`false`, `lock`把它交换成`true`, 如果它本来就是`true`就继续尝试, 而`unlock`方法只是把它重新设为`false`.

> 注意: 除了使用交换操作, 我们也可以使用比较并交换操作, 以原子方式检查该布尔值是否为`false`, 如果是就把它设为`true`:
>
> ```rust
> self.locked.compare_exchange_weak(
>     false, true, Acquire, Relaxed).is_ok()
> ```
>
> 这样写有点啰嗦, 但取决于你的口味, 它可能更容易理解, 因为它更清晰地表达了"操作可能失败也可能成功"这一概念. 不过它也可能产生略有不同的指令, 我们将在第7章看到这一点.

在`while`循环中, 我们使用了自旋循环提示(spin loop hint), 它告诉处理器我们正在自旋等待某些东西发生变化. 在大多数主流平台上, 这个提示会变成一条特殊指令, 让处理器核心针对这种情况优化自己的行为. 例如, 它可能暂时降低速度, 或者优先处理其他有用的事情. 不过, 与`thread::sleep`或`thread::park`这类阻塞操作不同, 自旋循环提示不会导致操作系统被调用, 从而让你的线程睡眠并把机会让给另一个线程.

> 注意: 一般来说, 在自旋循环中加入这样一个提示是个好主意. 视情况而定, 在再次尝试访问原子变量之前把这个提示执行多次甚至可能更好. 如果你在意最后几纳秒的性能, 想找出最优策略, 就必须针对你的具体使用场景做基准测试. 不幸的是, 这类基准测试的结论可能高度依赖硬件, 我们将在第7章看到这一点.

我们使用释放与获取内存排序(release and acquire ordering)来确保每一次`unlock()`调用都与随后的`lock()`调用建立起先行发生关系. 换句话说, 确保在锁住它之后, 我们可以放心地假定上一次它被锁住期间发生的事情都已经发生了. 这是释放与获取排序最经典的用例: 获取和释放一把锁.

图 4-1 展示了一种情况: 我们的`SpinLock`被用来保护对某些共享数据的访问, 两个线程同时尝试获取这把锁. 注意第一个线程上的`unlock`操作如何与第二个线程上的`lock`操作构成先行发生关系, 从而确保这两个线程无法并发地访问该数据.

图 4-1. 两个线程使用我们的`SpinLock`保护对某些共享数据的访问时, 它们之间的先行发生关系

## 不安全的自旋锁(An Unsafe Spin Lock)

我们上面的`SpinLock`类型拥有完全安全的接口, 因为就其本身而言, 即使被误用也不会造成任何未定义行为. 不过在大多数使用场景中, 它会被用来保护对某个共享变量的修改, 这意味着使用者仍然不得不编写`unsafe`的, 未经检查的代码.

为了提供更方便的接口, 我们可以修改`lock`方法, 让它返回一个指向该锁所保护数据的独占引用(`&mut T`), 因为在大多数使用场景中, 正是加锁操作保证了可以安全地假定拥有独占访问权.

为了做到这一点, 我们必须把这个类型改为对其所保护的数据类型泛型, 并增加一个字段来存放该数据. 由于即使自旋锁本身是共享的, 这份数据也可以被修改(或被独占访问), 我们需要使用内部可变性(见第1章的"内部可变性"一节), 为此我们会使用`UnsafeCell`:

```rust
use std::cell::UnsafeCell;

pub struct SpinLock<T> {
    locked: AtomicBool,
    value: UnsafeCell<T>,
}
```

出于谨慎, `UnsafeCell`没有实现`Sync`, 这意味着我们的类型现在不能再在线程之间共享了, 这使得它相当没用. 为了解决这个问题, 我们需要向编译器承诺: 我们的类型在线程之间共享确实是安全的. 不过, 由于这把锁可以被用来把类型`T`的值从一个线程发送到另一个线程, 我们必须把这个承诺限制在可以安全地在线程之间发送的类型上. 于是, 我们(不安全地)为所有实现了`Send`的`T`实现`SpinLock<T>`的`Sync`, 像这样:

```rust
unsafe impl<T> Sync for SpinLock<T> where T: Send {}
```

注意我们不需要要求`T`是`Sync`, 因为我们的`SpinLock<T>`一次只允许一个线程访问它所保护的`T`. 只有当我们想让多个线程同时访问时(就像读写锁对读者所做的那样), 才需要额外要求`T: Sync`.

接下来, 我们的`new`函数现在需要接收一个类型为`T`的值来初始化那个`UnsafeCell`:

```rust
impl<T> SpinLock<T> {
    pub const fn new(value: T) -> Self {
        Self {
            locked: AtomicBool::new(false),
            value: UnsafeCell::new(value),
        }
    }

    …
}
```

然后就到了有趣的部分: `lock`和`unlock`. 我们做这一切的目的, 是能够从`lock()`返回一个`&mut T`, 这样使用者在使用我们的锁保护他们的数据时就不必编写`unsafe`的, 未经检查的代码. 这意味着我们现在必须在自己的`lock`实现内部使用`unsafe`代码. `UnsafeCell`可以通过它的`get()`方法给我们一个指向其内容的裸指针(`*mut T`), 我们可以在`unsafe`块中把它转换成引用, 如下所示:

```rust
pub fn lock(&self) -> &mut T {
    while self.locked.swap(true, Acquire) {
        std::hint::spin_loop();
    }
    unsafe { &mut *self.value.get() }
}
```

由于`lock`的函数签名在输入和输出中都包含引用, `&self`和`&mut T`的生命周期被省略了, 并被假定为相同. (参见Rust Book的"Chapter 10: Generic Types, Traits, and Lifetimes"中的"Lifetime Elision"一节.) 我们可以通过手动写出来让生命周期变得显式, 像这样:

```rust
pub fn lock<'a>(&'a self) -> &'a mut T { … }
```

这清楚地表明返回的引用的生命周期与`&self`的生命周期相同. 这意味着我们声称这个返回的引用在锁本身存在期间一直有效.

如果我们假装`unlock()`不存在, 这将会是一个完全安全且健全的接口. `SpinLock`可以被锁住, 得到一个`&mut T`, 然后它就再也不能被锁住了, 这保证了该独占引用确实是独占的.

然而, 如果我们试图把`unlock()`方法加回来, 我们就需要一种方法来限制返回的引用的生命周期, 让它持续到下一次调用`unlock()`为止. 如果编译器懂英语, 也许下面这样能行:

```rust
pub fn lock<'a>(&self) -> &'a mut T
where
    'a ends at the next call to unlock() on self,
    even if that's done by another thread.
    Oh, and it also ends when self is dropped, of course.
    (Thanks!)
{ … }
```

不幸的是, 这不是合法的Rust. 与其试图向编译器解释这一限制, 我们不如向使用者解释. 为了把责任转移给使用者, 我们把`unlock`函数标记为`unsafe`, 并给他们留一条注释, 说明他们需要做什么才能保持健全:

```rust
/// 安全性: 来自lock()的&mut T必须已经不存在了!
/// (也不能作弊, 继续保留指向那个T的字段的引用!)
pub unsafe fn unlock(&self) {
    self.locked.store(false, Release);
}
```

## 使用锁守卫的安全接口(A Safe Interface Using a Lock Guard)

为了能够提供完全安全的接口, 我们需要把解锁操作绑定到`&mut T`的结束上. 我们可以通过把该引用包装进我们自己的类型来做到这一点: 这个类型的行为像引用, 同时还实现了`Drop` trait, 在它被`drop`时做些事情.

这样的类型通常被称为守卫(guard), 因为它实际上守护着锁的状态, 并对该状态负责, 直到它被`drop`.

我们的`Guard`类型将只包含一个指向`SpinLock`的引用, 这样它既能访问其`UnsafeCell`, 又能在稍后重置`AtomicBool`:

```rust
pub struct Guard<T> {
    lock: &SpinLock<T>,
}
```

然而, 如果我们尝试编译它, 编译器会告诉我们:

```text
error[E0106]: missing lifetime specifier
  --> src/lib.rs
   |
   |         lock: &SpinLock<T>,
   |               ^ expected named lifetime parameter
   |
help: consider introducing a named lifetime parameter
   |
   ~     pub struct Guard<'a, T> {
   |                      ^^^
   ~         lock: &'a SpinLock<T>,
   |                ^^
   |
```

显然, 这里不是可以省略生命周期的地方. 我们必须像编译器建议的那样, 明确地表明该引用具有有限的生命周期:

```rust
pub struct Guard<'a, T> {
    lock: &'a SpinLock<T>,
}
```

这保证了`Guard`的生命周期不会超过`SpinLock`.

接下来, 我们修改`SpinLock`上的`lock`方法, 让它返回一个`Guard`:

```rust
pub fn lock(&self) -> Guard<T> {
    while self.locked.swap(true, Acquire) {
        std::hint::spin_loop();
    }
    Guard { lock: self }
}
```

我们的`Guard`类型没有构造函数, 而且它的字段是私有的, 所以这是使用者获得`Guard`的唯一途径. 因此, 我们可以安全地假定: 只要存在一个`Guard`, 就意味着`SpinLock`已经被锁住了.

为了让`Guard<T>`表现得像一个(独占)引用, 透明地提供对`T`的访问, 我们必须如下实现特殊的`Deref`和`DerefMut` trait:

```rust
use std::ops::{Deref, DerefMut};

impl<T> Deref for Guard<'_, T> {
    type Target = T;
    fn deref(&self) -> &T {
        // 安全性: 这个Guard的存在本身
        // 就保证了我们已经以独占方式锁住了这把锁.
        unsafe { &*self.lock.value.get() }
    }
}

impl<T> DerefMut for Guard<'_, T> {
    fn deref_mut(&mut self) -> &mut T {
        // 安全性: 这个Guard的存在本身
        // 就保证了我们已经以独占方式锁住了这把锁.
        unsafe { &mut *self.lock.value.get() }
    }
}
```

作为最后一步, 我们为`Guard`实现`Drop`, 这样就能完全去掉那个不安全的`unlock`方法:

```rust
impl<T> Drop for Guard<'_, T> {
    fn drop(&mut self) {
        self.lock.locked.store(false, Release);
    }
}
```

就这样, 借助`Drop`和Rust类型系统的魔力, 我们给自己的`SpinLock`类型提供了一个完全安全(而且有用)的接口.

让我们试一试:

```rust
fn main() {
    let x = SpinLock::new(Vec::new());
    thread::scope(|s| {
        s.spawn(|| x.lock().push(1));
        s.spawn(|| {
            let mut g = x.lock();
            g.push(2);
            g.push(2);
        });
    });
    let g = x.lock();
    assert!(g.as_slice() == [1, 2, 2] || g.as_slice() == [2, 2, 1]);
}
```

上面的程序展示了我们的`SpinLock`用起来有多简单. 多亏了`Deref`和`DerefMut`, 我们可以直接在守卫上调用`Vec::push`方法. 也多亏了`Drop`, 我们不必操心解锁.

显式解锁也是可以的, 只要调用`drop(g)`来`drop`守卫即可. 如果你过早地尝试解锁, 就会通过一个编译器错误看到守卫在履行职责. 例如, 如果你在两行`push(2)`之间插入`drop(g);`, 第二个`push`将无法通过编译, 因为此时你已经`drop`了`g`:

```text
error[E0382]: borrow of moved value: `g`
  --> src/lib.rs
   |
   |     drop(g);
   |          - value moved here
   |     g.push(2);
   |     ^^^^^^^^^ value borrowed here after move
```

多亏了Rust的类型系统, 我们可以放心, 像这样的错误在我们运行程序之前就会被捕获.

## 小结(Summary)

- 自旋锁是一种在等待时忙循环(也就是自旋)的互斥锁.
- 自旋可以降低延迟, 但也可能浪费时钟周期并降低性能.
- 自旋循环提示`std::hint::spin_loop()`可以用来告知处理器这是一个自旋循环, 这可能提高其效率.
- `SpinLock<T>`只需要一个`AtomicBool`和一个`UnsafeCell<T>`就能实现, 后者是内部可变性所必需的(见第1章的"内部可变性"一节).
- `unlock`和`lock`操作之间的先行发生关系是防止数据竞争所必需的, 否则会导致未定义行为.
- 释放与获取内存排序非常适合这个用例.
- 当为了避免未定义行为而做出未经检查的假设时, 可以通过把函数标记为`unsafe`来把责任转移给调用者.
- `Deref`和`DerefMut` trait可以用来让一个类型表现得像引用, 透明地提供对另一个对象的访问.
- `Drop` trait可以用来在对象被`drop`时做些什么, 比如当它离开作用域时, 或者当它被传给`drop()`时.
- 锁守卫是一种有用的设计模式: 用一个特殊的类型来表示对一把已锁定的锁的(安全)访问. 这样的类型通常借助`Deref` trait表现得类似引用, 并通过`Drop` trait实现自动解锁.
