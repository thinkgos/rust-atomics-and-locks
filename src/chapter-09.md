# 第9章 构建我们自己的锁

在本章中, 我们将构建我们自己的互斥锁(mutex), 条件变量(condition variable)和读写锁(reader-writer lock). 对它们中的每一个, 我们都会从一个非常基础的版本开始, 然后对它进行扩展, 使它更高效.

由于我们不打算使用标准库中的锁类型(那属于作弊), 我们将不得不使用第8章中的工具, 才能让线程在没有忙循环(busy-looping)的情况下等待. 不过, 正如我们在那一章中所看到的, 操作系统提供的可用工具在不同平台上差异很大, 这使得构建能在各平台通用的东西变得困难.

幸运的是, 大多数现代操作系统都支持类似futex的功能, 或者至少支持唤醒和等待操作. 正如我们在第8章中所看到的, Linux自2003年起通过futex系统调用(syscall)支持它们, Windows自2012年起通过`WaitOnAddress`系列函数支持它们, FreeBSD自2016年起作为`_umtx_op`系统调用的一部分支持它们, 等等.

最值得注意的例外是macOS. 虽然它的内核确实支持这些操作, 但并没有通过任何稳定的, 可公开使用的, 我们能用的C函数暴露出来. 不过, macOS确实附带了一个较新版本的libc++, 它是C++标准库的一个实现. 这个库包含对C++20的支持, 而C++20正是内置了非常基础的原子等待和唤醒操作(比如`std::atomic<T>::wait()`)的那个C++版本. 虽然由于种种原因, 从Rust中使用它有些棘手, 但它确实是可行的, 这让我们在macOS上也能获得基础的类似futex的等待和唤醒功能.

我们不会深入那些肮脏的细节, 而是改用crates.io上的`atomic-wait` crate, 由它来为我们的加锁原语(locking primitive)提供构建块. 这个crate只提供三个函数: `wait()`, `wake_one()`和`wake_all()`. 它为所有主流平台实现了这些函数, 使用的是我们上面讨论过的各种平台特定实现. 这意味着, 只要我们坚持使用这三个函数, 就不必再考虑任何平台特定的细节.

这些函数的行为与我们在第8章"Futex"一节中为Linux实现的同名函数一样, 但让我们快速回顾一下它们是如何工作的:

`wait(&AtomicU32, u32)`

这个函数用于等待, 直到原子变量不再包含给定的值为止. 如果原子变量中存储的值等于给定的值, 它就会阻塞. 当另一个线程修改了该原子变量的值时, 那个线程需要在同一个原子变量上调用下面某个唤醒函数, 把正在等待的线程从睡眠中唤醒.

这个函数可能会在没有对应的唤醒操作的情况下虚假地(spuriously)返回. 所以请务必在它返回之后检查原子变量的值, 必要时重复调用`wait()`.

`wake_one(&AtomicU32)`

这会唤醒一个当前阻塞在同一个原子变量上的`wait()`的线程. 在修改原子变量之后立刻使用它, 以便把这一变化告知一个正在等待的线程.

`wake_all(&AtomicU32)`

这会唤醒所有当前阻塞在同一个原子变量上的`wait()`的线程. 在修改原子变量之后立刻使用它, 以便把这一变化告知那些正在等待的线程.

只支持32位原子操作(atomics), 因为这是所有主流平台都支持的唯一大小.

> 注意: 在第8章"Futex"一节中, 我们讨论了一个非常小的示例, 展示了这些函数在实践中是如何使用的. 如果你已经忘记了, 务必在继续之前看看那个示例.

要使用`atomic-wait` crate, 请把`atomic-wait = "1"`添加到你的`Cargo.toml`中的`[dependencies]`小节; 或者运行`cargo add atomic-wait@1`, 它会替你完成这件事. 这三个函数定义在该crate的根上, 可以用`use atomic_wait::{wait, wake_one, wake_all};`导入.

> 注意: 到你读到这里的时候, 这个crate可能已经有更新的版本了, 但本章针对的只有主版本1. 更新的版本可能没有兼容的接口.

既然我们已经准备好了基础的构建块, 那就开始吧.

## 互斥锁(Mutex)

在构建我们的`Mutex<T>`时, 我们会把第4章中的`SpinLock<T>`类型当作参照. 与阻塞无关的部分, 比如锁守卫(lock guard)类型的设计, 将保持不变.

让我们从类型定义开始. 与自旋锁(spin lock)相比我们必须做一处改动: 不再使用设为`false`或`true`的`AtomicBool`, 而是使用设为0或1的`AtomicU32`, 这样我们才能把它用于原子等待和唤醒函数.

```rust
pub struct Mutex<T> {
    /// 0: 未加锁
    /// 1: 已加锁
    state: AtomicU32,
    value: UnsafeCell<T>,
}
```

和自旋锁一样, 我们需要承诺`Mutex<T>`可以在线程之间共享, 即使它包含一个吓人的`UnsafeCell`:

```rust
unsafe impl<T> Sync for Mutex<T> where T: Send {}
```

我们还会添加一个`MutexGuard`类型, 它实现`Deref` trait, 以提供完全安全的加锁接口, 就像我们在第4章"使用锁守卫的安全接口"一节中所做的那样:

```rust
pub struct MutexGuard<'a, T> {
    mutex: &'a Mutex<T>,
}

impl<T> Deref for MutexGuard<'_, T> {
    type Target = T;
    fn deref(&self) -> &T {
        unsafe { &*self.mutex.value.get() }
    }
}

impl<T> DerefMut for MutexGuard<'_, T> {
    fn deref_mut(&mut self) -> &mut T {
        unsafe { &mut *self.mutex.value.get() }
    }
}
```

> 注意: 关于锁守卫类型的设计与运作方式, 参见第4章"使用锁守卫的安全接口"一节.

在进入有趣的部分之前, 我们也顺手把`Mutex::new`函数解决掉.

```rust
impl<T> Mutex<T> {
    pub const fn new(value: T) -> Self {
        Self {
            state: AtomicU32::new(0), // 未加锁状态
            value: UnsafeCell::new(value),
        }
    }

    …
}
```

既然这些都已经解决了, 就只剩下两块内容: 加锁(`Mutex::lock()`)和解锁(`Drop for MutexGuard<T>`).

我们为自旋锁实现的`lock`函数使用原子交换操作来尝试获取锁, 如果它成功地把状态从"未加锁"改成了"已加锁", 就返回. 如果失败, 它就立刻再试一次.

要锁住我们的互斥锁, 我们做的事情几乎一样, 只是改用`wait()`在再次尝试之前等待:

```rust
pub fn lock(&self) -> MutexGuard<T> {
    // 把状态设为 1: 已加锁.
    while self.state.swap(1, Acquire) == 1 {
        // 如果它已经加锁了..
        // .. 那就等待, 除非状态不再是 1.
        wait(&self.state, 1);
    }
    MutexGuard { mutex: self }
}
```

> 注意: 关于内存排序(memory ordering), 同样的推理也适用于我们的自旋锁. 细节请回看第4章.

注意`wait()`函数只会在我们调用它的那一刻状态仍然是1(已加锁)时才阻塞, 这样我们就不必担心在交换操作和等待操作之间错过一次唤醒调用.

守卫类型的`Drop`实现负责解锁互斥锁. 解锁我们的自旋锁很简单: 只要把状态设回`false`(未加锁)即可. 但对我们的互斥锁来说, 这还不够. 如果有线程正在等待锁住这个互斥锁, 除非我们用一次唤醒操作通知它, 否则它不会知道互斥锁已经被解锁了. 如果我们不唤醒它, 它很可能会永远睡下去. (也许它运气不错, 恰好在合适的时候被虚假唤醒, 但我们还是别指望这个.)

所以, 我们不仅要把状态设回0(未加锁), 还要紧接着调用`wake_one()`:

```rust
impl<T> Drop for MutexGuard<'_, T> {
    fn drop(&mut self) {
        // 把状态设回 0: 未加锁.
        self.mutex.state.store(0, Release);
        // 唤醒正在等待的线程之一(如果有的话).
        wake_one(&self.mutex.state);
    }
}
```

唤醒一个线程就够了, 因为即使有多个线程在等待, 它们之中也只有一个能拿到锁. 下一个锁住它的线程在用完锁之后会唤醒另一个线程, 如此继续. 一次唤醒不止一个线程, 只会让那些线程白白失望: 除了其中一个之外, 其余线程都会发现自己的加锁机会被另一个幸运的线程抢走了, 然后重新回去睡觉, 这浪费了宝贵的处理器时间.

注意, 并不保证我们唤醒的那个线程一定能拿到锁. 另一个线程仍然可能在它得到机会之前抢到锁.

这里要做一个重要的观察: 如果没有等待和唤醒函数, 这个互斥锁实现在技术上仍然是正确的(也就是说, 内存安全的). 因为`wait()`操作可能会虚假唤醒, 我们无法对它的返回时机做任何假设. 我们仍然必须自己管理加锁原语的状态. 如果我们去掉等待和唤醒函数调用, 我们的互斥锁就会与自旋锁基本相同.

一般来说, 从内存安全的角度看, 原子等待和唤醒函数从来都不是正确性的一个因素. 它们只是一个(非常重大的)优化, 用来避免忙循环. 这并不意味着一个低效到无法使用的锁在任何实际标准下都会被算作"正确", 但在试图推理不安全的Rust代码时, 这一认识会很有帮助.

> Lock API
>
> 如果你打算把实现Rust锁当作一项新的业余爱好, 你可能会很快对那些为了提供安全接口而涉及的样板代码感到厌烦. 也就是说, `UnsafeCell`, `Sync`实现, 守卫类型, `Deref`实现, 等等.
>
> crates.io上的`lock_api` crate可以用来自动处理所有这些事情. 你只需要做一个表示锁状态的类型, 并通过(不安全的)`lock_api::RawMutex` trait提供(不安全的)加锁和解锁函数.
>
> 作为回报, `lock_api::Mutex`类型会在你的锁实现的基础上, 为你提供一个完全安全且符合人体工程学的互斥锁类型, 包括一个互斥锁守卫.

### 避免系统调用(Avoiding Syscalls)

我们的互斥锁中最慢的部分远远是等待和唤醒, 因为它们(可能)会导致一次系统调用, 也就是一次进入操作系统内核的调用. 像这样与内核对话是一个相当繁琐的过程, 往往会很慢, 尤其是与原子操作相比. 所以, 对于高性能的互斥锁实现, 我们应该尽可能避免等待和唤醒调用.

幸运的是, 我们已经完成了一半. 因为我们的加锁函数中的`while`循环在调用`wait()`之前会检查状态, 所以在不需要等待的情况下, 也就是互斥锁之前没有被锁住时, 等待操作会被完全跳过. 不过, 我们在解锁时会无条件地调用`wake_one()`函数.

如果我们知道没有其他线程在等待, 就可以跳过`wake_one()`. 要知道是否有线程在等待, 我们需要自己记录这一信息.

我们可以把"已加锁"这一状态拆成两个独立的状态来做到这一点: "已加锁, 没有等待者"和"已加锁, 有等待者". 我们将为此使用值1和2, 并更新结构体定义中`state`字段的文档注释:

```rust
pub struct Mutex<T> {
    /// 0: 未加锁
    /// 1: 已加锁, 没有其他线程在等待
    /// 2: 已加锁, 有其他线程在等待
    state: AtomicU32,
    value: UnsafeCell<T>,
}
```

现在, 对于未加锁的互斥锁, 我们的`lock`函数仍然需要把状态设为1来锁住它. 不过, 如果它已经加锁了, 我们的`lock`函数现在需要在进入睡眠之前把状态设为2, 这样解锁函数才能知道有线程在等待.

为此, 我们首先用一个比较并交换(compare-and-exchange)函数尝试把状态从0改成1. 如果成功, 我们就锁住了互斥锁, 并且由于它之前没有被锁住, 我们知道没有其他等待者. 如果失败, 那一定是因为互斥锁当前已被锁住(处于状态1或2). 在这种情况下, 我们会用一次原子交换操作把它设为2. 如果这次交换操作返回的旧值是1或2, 那就意味着互斥锁确实仍然被锁着, 只有在这种情况下我们才用`wait()`阻塞到它发生变化. 如果交换操作返回0, 那就意味着我们通过把它的状态从0改成2成功地锁住了互斥锁.

```rust
pub fn lock(&self) -> MutexGuard<T> {
    if self.state.compare_exchange(0, 1, Acquire, Relaxed).is_err() {
        while self.state.swap(2, Acquire) != 0 {
            wait(&self.state, 2);
        }
    }
    MutexGuard { mutex: self }
}
```

现在, 我们的解锁函数可以利用这一新信息, 在没必要的时候跳过`wake_one()`调用. 我们不再只是存储一个0来解锁互斥锁, 而是改用交换操作, 这样就能查看它之前的值. 只有当那个值为2时, 我们才继续唤醒一个线程:

```rust
impl<T> Drop for MutexGuard<'_, T> {
    fn drop(&mut self) {
        if self.mutex.state.swap(0, Release) == 2 {
            wake_one(&self.mutex.state);
        }
    }
}
```

注意, 在把状态设回零之后, 它就不再表示是否有线程在等待了. 被唤醒的那个线程负责把状态设回2, 以确保其他等待的线程不会被遗忘. 这就是为什么比较并交换操作没有放在我们`lock`函数的`while`循环里. 这确实意味着, 一个线程在加锁时每`wait()`一次, 在解锁时也会相应地调用一次`wake_one()`, 即使那并不必要. 不过, 最重要的是, 在无竞争(uncontended)的情况下, 也就是线程们没有同时尝试获取锁的理想情况下, `wait()`和`wake_one()`调用都被完全避免了.

在两个线程并发尝试锁住我们的`Mutex`的情形中, 其操作与先行发生(happens-before)关系如图 9-1 所示. 第一个线程通过把状态从0改成1锁住了互斥锁. 此时第二个线程将无法获取锁, 因此在把状态从1改成2之后进入睡眠. 当第一个线程解锁`Mutex`时, 它把状态交换回0. 由于之前的值是2, 表示有线程在等待, 它调用`wake_one()`来唤醒第二个线程. 注意, 我们并不依赖唤醒和等待操作之间的任何先行发生关系. 虽然唤醒操作很可能就是唤醒等待线程的那个操作, 但先行发生关系是通过获取交换操作观察到释放交换操作所存储的值而建立的.

图 9-1. 两个线程并发尝试锁住我们的`Mutex`时, 它们之间的先行发生关系

### 进一步优化(Optimizing Further)

到了这一步, 似乎没有太多可以进一步优化的地方了. 在无竞争的情况下, 我们执行零次系统调用, 剩下的就只有两个非常简单的原子操作.

要避免等待和唤醒操作的唯一办法, 就是回到我们的自旋锁实现. 虽然自旋通常非常低效, 但它至少避免了系统调用的潜在开销. 自旋可能更高效的唯一情况, 是只需要等待非常短的时间.

对于锁住互斥锁来说, 这种情况只出现在当前持有锁的线程正在另一个处理器核心上并行运行, 并且只会非常短暂地持有锁的时候. 不过, 这是一种非常常见的情况.

我们可以尝试结合这两种做法各自的优点: 在求助于调用`wait()`之前先自旋很短的一段时间. 这样, 如果锁被很快释放, 我们根本不需要调用`wait()`, 同时又避免了占用不合理数量的处理器时间, 那些时间本可以被其他线程更好地利用.

实现这一点只需要改动我们的`lock`函数.

为了让事情在无竞争的情况下尽可能高效, 我们会把原来的比较并交换操作保留在`lock`函数的开头. 我们会把自旋等待留给一个单独的函数.

```rust
impl<T> Mutex<T> {
    …

    pub fn lock(&self) -> MutexGuard<T> {
        if self.state.compare_exchange(0, 1, Acquire, Relaxed).is_err() {
            // 锁已经被锁住了. :(
            lock_contended(&self.state);
        }
        MutexGuard { mutex: self }
    }
}

fn lock_contended(state: &AtomicU32) {
    …
}
```

在`lock_contended`中, 我们可以简单地把同样的比较并交换操作重复几百次, 然后再进入等待循环. 不过, 比较并交换操作通常试图获得相关缓存行(cache line)的独占访问权(见第7章中的"MESI协议"), 在反复执行时, 这可能比简单的加载操作更昂贵.

考虑到这一点, 我们得到下面这个`lock_contended`实现:

```rust
fn lock_contended(state: &AtomicU32) {
    let mut spin_count = 0;

    while state.load(Relaxed) == 1 && spin_count < 100 {
        spin_count += 1;
        std::hint::spin_loop();
    }

    if state.compare_exchange(0, 1, Acquire, Relaxed).is_ok() {
        return;
    }

    while state.swap(2, Acquire) != 0 {
        wait(state, 2);
    }
}
```

首先, 我们最多自旋100次, 像我们在第4章中那样使用自旋循环提示. 我们只在互斥锁已加锁且没有等待者时自旋. 如果已经有另一个线程在等待, 那就意味着它因为等得太久而放弃了自旋, 这可以表明自旋对这个线程来说很可能也没什么用.

> 注意: 一百个周期的自旋时长基本上是随意选定的. 一次迭代所需的时间和一次系统调用(也就是我们想要避免的东西)的时长都严重依赖于平台. 大量的基准测试可以帮助选出正确的数字, 但不幸的是并没有一个唯一正确的答案. Rust标准库中`std::sync::Mutex`的Linux实现, 至少是Rust 1.66.0中的那个, 使用的自旋计数是100.

在锁状态发生变化之后, 我们会再尝试一次把它设为1来加锁, 然后才放弃并开始等待. 正如我们之前讨论过的, 在调用`wait()`之后, 我们就不能再通过把状态设为1来锁住互斥锁了, 因为那可能导致其他等待者被遗忘.

> Cold与Inline属性(Cold and Inline Attributes)
>
> 你可以给`lock_contended`函数定义加上`#[cold]`属性, 帮助编译器理解这个函数在常见的(无竞争的)情况下不会被调用, 这有助于对`lock`方法进行优化.
>
> 此外, 你还可以给`Mutex`和`MutexGuard`的方法加上`#[inline]`属性, 告诉编译器内联它们可能是个好主意: 把生成的指令直接放在调用该方法的位置. 这是否能提升性能总体上很难说, 但对于像这样非常小的函数, 通常是可以的.

### 基准测试(Benchmarking)

测试一个互斥锁实现的性能很难. 写一个基准测试并得到一些数字很容易, 但得到任何有意义的数字非常难.

把一个互斥锁实现优化到在某个特定基准测试中表现得非常好相对容易, 但没什么用. 毕竟, 我们的目标是要做出在真实世界的程序中表现良好的东西, 而不只是在测试程序中.

我们将尝试写两个简单的基准测试, 表明我们的优化至少在某些用例中带来了一些正面效果, 但请记住, 任何结论都不一定在其他场景中成立.

在我们的第一个测试中, 我们会创建一个`Mutex`, 并在同一个线程上对它加锁和解锁几百万次, 同时测量所需的总时间. 这是一个针对简单的无竞争场景的测试, 其中从来没有任何需要被唤醒的线程. 希望这能向我们展示2状态版本和3状态版本之间的显著差异.

```rust
fn main() {
    let m = Mutex::new(0);
    std::hint::black_box(&m);
    let start = Instant::now();
    for _ in 0..5_000_000 {
        *m.lock() += 1;
    }
    let duration = start.elapsed();
    println!("locked {} times in {:?}", *m.lock(), duration);
}
```

> 注意: 我们使用`std::hint::black_box`(就像我们在第7章"对性能的影响"一节中所做的那样)来强制编译器假定可能还有更多代码会访问这个互斥锁, 从而阻止它把循环或加锁操作优化掉.

结果会因硬件和操作系统不同而差异很大. 在一台配有较新AMD处理器的特定Linux计算机上尝试, 我们未优化的2状态互斥锁总时间约为400毫秒, 而我们更优化的3状态互斥锁约为40毫秒. 十倍的提升! 在另一台配有较老Intel处理器的Linux计算机上, 差异甚至更大: 约为1800毫秒对60毫秒. 这证实了增加第三个状态确实可以是一个非常重要的优化.

然而, 在一台运行macOS的计算机上运行这个测试, 会产生完全不同的结果: 两个版本都约为50毫秒, 这表明这一切都高度依赖于平台.

事实证明, 我们在macOS上使用的libc++的`std::atomic<T>::wake()`实现已经做了自己的簿记(bookkeeping), 独立于内核, 以避免不必要的系统调用. Windows上的`WakeByAddressSingle()`也是如此.

避免调用这些函数仍然可以带来略好的性能, 因为它们的实现远非平凡, 尤其是因为它们无法在原子变量本身中存储任何信息. 不过, 如果我们只针对这些操作系统, 我们就该质疑给互斥锁增加第三个状态是否真的值得这番努力.

要看看我们的自旋优化是否带来了任何正面差异, 我们需要一个不同的基准测试: 一个竞争激烈的测试, 让多个线程反复尝试锁住一个已经加锁的互斥锁.

让我们试试这样一个场景: 四个线程并发地尝试对一个互斥锁加锁和解锁几百万次:

```rust
fn main() {
    let m = Mutex::new(0);
    std::hint::black_box(&m);
    let start = Instant::now();
    thread::scope(|s| {
        for _ in 0..4 {
            s.spawn(|| {
                for _ in 0..5_000_000 {
                    *m.lock() += 1;
                }
            });
        }
    });
    let duration = start.elapsed();
    println!("locked {} times in {:?}", *m.lock(), duration);
}
```

注意, 这是一个极端且不现实的场景. 互斥锁只会被持有极短的时间(只是为了把一个整数加一), 而且线程在解锁之后会立刻再次尝试锁住它. 不同的场景很可能会得到非常不同的结果.

让我们像之前一样在同样的两台Linux计算机上运行这个基准测试. 在那台配有较老Intel处理器的计算机上, 我们不自旋的互斥锁版本结果约为900毫秒, 而使用自旋版本时约为750毫秒. 有所改善! 然而, 在那台配有较新AMD处理器的计算机上, 我们得到相反的结果: 不自旋约为650毫秒, 自旋约为800毫秒.

总之, 关于自旋是否真的能提升性能, 不幸的是答案就是"视情况而定", 即使只看一个场景也是如此.

## 条件变量(Condition Variable)

让我们继续做点更有意思的事: 实现一个条件变量.

正如我们在第1章"条件变量"一节中所看到的, 条件变量与互斥锁一起使用, 用来等待受互斥锁保护的数据满足某个条件. 它有一个`wait`方法, 会解锁一个互斥锁, 等待一个信号, 然后再次锁住同一个互斥锁. 信号由其他线程发出, 通常是在修改了受互斥锁保护的数据之后立刻发出, 发给一个等待的线程(通常称为"通知一个"(notify one)或"信号"(signal))或者所有等待的线程(通常称为"通知全部"(notify all)或"广播"(broadcast)).

虽然条件变量会尽量让等待的线程一直睡到它被通知为止, 但等待的线程有可能在没有对应信号的情况下被虚假唤醒. 不过, 条件变量的等待操作在返回之前仍然会重新锁住互斥锁.

注意这个接口与我们的类似futex的`wait()`, `wake_one()`和`wake_all()`函数几乎完全相同. 主要区别在于用来防止丢失信号的机制. 条件变量会在解锁互斥锁之前就开始"监听"信号, 以免错过紧接着到来的任何信号, 而我们的futex风格`wait()`函数依赖于对原子变量状态的检查, 以确保等待仍然是个好主意.

这就引出了下面这个条件变量的最小实现思路: 如果我们确保每次通知都会改变一个原子变量(比如一个计数器), 那么我们的`Condvar::wait()`方法需要做的就只是在解锁互斥锁之前检查那个变量的值, 并在解锁之后把它传给futex风格的`wait()`函数. 这样, 如果自解锁互斥锁以来有任何通知信号到达, 它就不会进入睡眠.

让我们试试看!

我们从一个只包含单个`AtomicU32`的`Condvar`结构体开始, 把它初始化为零:

```rust
pub struct Condvar {
    counter: AtomicU32,
}

impl Condvar {
    pub const fn new() -> Self {
        Self { counter: AtomicU32::new(0) }
    }

    …
}
```

通知方法很简单. 它们只需要改变计数器, 并使用对应的唤醒操作来通知正在等待的线程:

```rust
pub fn notify_one(&self) {
    self.counter.fetch_add(1, Relaxed);
    wake_one(&self.counter);
}

pub fn notify_all(&self) {
    self.counter.fetch_add(1, Relaxed);
    wake_all(&self.counter);
}
```

(我们稍后会讨论内存排序.)

`wait`方法会接收一个`MutexGuard`, 因为它代表着互斥锁已被锁住的证明. 它也会返回一个`MutexGuard`, 因为它在返回之前会确保互斥锁再次被锁住.

正如我们上面勾勒的那样, 这个方法会先检查计数器的当前值, 然后再解锁互斥锁. 在解锁互斥锁之后, 只有当计数器没有发生变化时它才应该等待, 以确保我们没有错过任何信号. 代码如下所示:

```rust
pub fn wait<'a, T>(&self, guard: MutexGuard<'a, T>) -> MutexGuard<'a, T> {
    let counter_value = self.counter.load(Relaxed);

    // 通过丢弃守卫来解锁互斥锁,
    // 但记住这个互斥锁, 以便稍后能再次锁住它.
    let mutex = guard.mutex;
    drop(guard);

    // 等待, 但只在计数器自解锁以来没有变化的情况下.
    wait(&self.counter, counter_value);

    mutex.lock()
}
```

> 注意: 这里使用了`MutexGuard`的私有`mutex`字段. Rust中的可见性是基于模块的, 所以如果你在`MutexGuard`之外的另一个模块中定义这些, 你就需要把`MutexGuard`的`mutex`字段标记为例如`pub(crate)`, 才能让crate中的其他模块使用它.

在我们为完成条件变量而庆祝之前, 先花点时间想想内存排序.

当互斥锁被锁住时, 没有其他线程能改变受互斥锁保护的数据. 因此, 我们不需要担心解锁互斥锁之前的通知, 因为只要我们持有互斥锁, 数据上就不可能发生任何事情来让我们改变想去睡觉等待的主意.

我们唯一感兴趣的情况是: 在我们释放互斥锁之后, 另一个线程过来锁住了互斥锁, 修改了受保护的数据, 并向我们发出信号(希望是在解锁互斥锁之后).

在这种情况下, `Condvar::wait()`中解锁互斥锁与通知线程中锁住互斥锁之间存在先行发生关系. 正是这个先行发生关系保证了我们的放宽加载(它发生在解锁之前)会观察到通知中放宽增量操作(它发生在加锁之后)之前的值.

我们不知道`wait()`操作会看到增量之前还是之后的值, 因为在那个时刻没有任何东西保证任何顺序. 不过, 这并不重要, 因为`wait()`相对于对应的唤醒操作是原子地运作的. 它要么看到新值, 这种情况下它根本不会进入睡眠, 要么看到旧值, 这种情况下它会进入睡眠, 并将被通知中对应的`wake_one()`或`wake_all()`调用唤醒.

在一个线程使用`Condvar::wait()`等待某些受互斥锁保护的数据发生变化, 并被第二个修改了数据并调用`Condvar::wake_one()`的线程唤醒的情形中, 其操作与先行发生关系如图 9-2 所示. 注意, 由于解锁和加锁操作, 第一次加载操作保证会观察到值在增量之前的状态.

我们还应该考虑计数器溢出时会发生什么.

计数器的实际值并不重要, 只要它在每次通知之后都不同就行. 不幸的是, 在四十多亿次通知之后, 计数器会溢出并从零重新开始, 回到以前用过的值.

从技术上讲, 我们的`Condvar::wait()`实现有可能在本不该睡的时候睡过去: 如果它恰好错过了4,294,967,296次通知(或者这个数的任意倍数), 计数器就会溢出并绕回到它之前的值.

图 9-2. 一个线程使用`Condvar::wait()`并被另一个使用`Condvar::notify_one()`的线程唤醒时, 其中的操作与先行发生关系

认为这种情况发生的概率可以忽略不计是完全合理的. 与我们在互斥锁加锁方法中所做的不同, 我们在这里被唤醒后不会重新检查状态并重复调用`wait()`, 所以我们只需要担心在计数器的放宽加载与`wait()`调用之间发生一次溢出往返. 如果一个线程能被中断那么久, 以至于允许(恰好)那么多次通知发生, 那么很可能已经有什么地方出了严重的问题, 程序也已经变得无响应了. 到那时, 人们大可以合理地说, 线程多睡不醒这一点微不足道的额外风险已经不再重要.

> 注意: 在支持带时间限制的futex风格等待的平台上, 可以通过给等待操作设置几秒的超时来缓解溢出的风险. 发送四十亿次通知会花费长得多的时间, 到那时几秒的额外风险影响很小. 这完全消除了程序因某个等待的线程错误地永远睡下去而卡死的风险.

让我们看看它能不能工作!

```rust
#[test]
fn test_condvar() {
    let mutex = Mutex::new(0);
    let condvar = Condvar::new();

    let mut wakeups = 0;

    thread::scope(|s| {
        s.spawn(|| {
            thread::sleep(Duration::from_secs(1));
            *mutex.lock() = 123;
            condvar.notify_one();
        });

        let mut m = mutex.lock();
        while *m < 100 {
            m = condvar.wait(m);
            wakeups += 1;
        }

        assert_eq!(*m, 123);
    });

    // 检查主线程确实等待了(而不是忙循环),
    // 同时仍然允许少量虚假唤醒.
    assert!(wakeups < 10);
}
```

我们统计条件变量从其`wait`方法返回的次数, 以确保它确实进入了睡眠. 如果那个数字非常大, 就说明我们反而不小心在自旋循环了. 测试这一点很重要, 因为一个从不睡眠的条件变量仍然会产生"正确"的行为, 但实际上会把等待循环变成自旋循环.

如果我们运行这个测试, 就会看到它编译并顺利通过, 这证实我们的条件变量确实让主线程睡了过去. 当然, 这并不能证明它的实现是正确的. 一个涉及许多线程的长时间压力测试, 最好在具有弱排序处理器架构的计算机上运行, 可以在必要时用来获得更多信心.

### 避免系统调用(Avoiding Syscalls)

正如我们在前面"避免系统调用"一节中所认识到的, 优化一个加锁原语主要就是避免不必要的等待和唤醒操作.

就我们的条件变量而言, 试图避免`Condvar::wait()`实现中的`wait()`调用没有多大意义. 当一个线程决定在一个条件变量上等待时, 它已经检查过它等待的事情还没有发生, 而且它需要进入睡眠. 如果这次等待不是必要的, 它根本就不会调用`Condvar::wait()`.

不过, 如果没有线程在等待, 我们可以避免`wake_one()`和`wake_all()`调用, 这和我们为`Mutex`所做的类似.

一个简单的做法是记录正在等待的线程数量. 我们的`wait`方法需要在等待之前把它加一, 并在完成后把它减一. 然后我们的通知方法就可以在那个数字为零时跳过发送信号.

所以, 我们给`Condvar`结构体加一个新字段来记录活跃等待者的数量:

```rust
pub struct Condvar {
    counter: AtomicU32,
    num_waiters: AtomicUsize, // 新增!
}

impl Condvar {
    pub const fn new() -> Self {
        Self {
            counter: AtomicU32::new(0),
            num_waiters: AtomicUsize::new(0), // 新增!
        }
    }

    …
}
```

通过给`num_waiters`使用`AtomicUsize`, 我们就不必担心它会溢出. `usize`大到足以数清内存中的每一个字节, 所以如果我们假设每个活跃线程至少占用一个字节的内存, 它就绝对足以数清任何数量的并发存在的线程.

接下来, 我们更新通知函数, 在没有等待者时什么都不做:

```rust
pub fn notify_one(&self) {
    if self.num_waiters.load(Relaxed) > 0 { // 新增!
        self.counter.fetch_add(1, Relaxed);
        wake_one(&self.counter);
    }
}

pub fn notify_all(&self) {
    if self.num_waiters.load(Relaxed) > 0 { // 新增!
        self.counter.fetch_add(1, Relaxed);
        wake_all(&self.counter);
    }
}
```

(我们稍后会讨论内存排序.)

最后, 也是最重要的, 我们在`wait`方法的开头把它加一, 并在它被唤醒后立刻减一:

```rust
pub fn wait<'a, T>(&self, guard: MutexGuard<'a, T>) -> MutexGuard<'a, T> {
    self.num_waiters.fetch_add(1, Relaxed); // 新增!

    let counter_value = self.counter.load(Relaxed);

    let mutex = guard.mutex;
    drop(guard);

    wait(&self.counter, counter_value);

    self.num_waiters.fetch_sub(1, Relaxed); // 新增!

    mutex.lock()
}
```

我们应该再次仔细地问自己, 放宽内存排序对于所有这些原子操作来说是否足够.

我们引入的一个新的潜在风险是: 某个通知方法观察到`num_waiters`为零, 于是跳过了它的唤醒操作, 而实际上有一个线程需要被唤醒. 当一个通知方法在增量操作之前或者减量操作之后观察到该值时, 就可能发生这种情况.

正如计数器的放宽加载一样, 等待者在增加`num_waiters`时仍然持有互斥锁这一事实, 确保了在解锁互斥锁之后发生的任何对`num_waiters`的加载都不会看到它在增量之前的值.

我们也不需要担心通知线程"过早地"观察到减量后的值, 因为一旦减量操作被执行(也许是在一次虚假唤醒之后), 等待的线程反正也不再需要被唤醒了.

换句话说, 由互斥锁建立的先行发生关系仍然提供了我们需要的全部保证.

### 避免虚假唤醒(Avoiding Spurious Wake-ups)

我们优化条件变量的另一种方式, 是避免虚假唤醒. 每次线程被唤醒时, 它都会尝试锁住互斥锁, 有可能与其他线程竞争, 这可能对性能产生很大影响.

底层的`wait()`操作发生虚假唤醒是相当罕见的, 但我们的条件变量实现很容易让`notify_one()`导致不止一个线程停止等待. 如果一个线程正处于进入睡眠的过程中, 刚刚加载了计数器的值, 但还没有睡下去, 那么一次`notify_one()`调用会由于更新后的计数器而阻止那个线程进入睡眠, 但它也会因为随后执行的`wake_one()`操作而唤醒第二个线程. 这两个线程随后都会争着去锁住互斥锁, 浪费宝贵的处理器时间.

这听起来像是很少发生的情况, 但实际上很容易发生, 原因在于互斥锁最终是如何同步这些线程的. 一个将要调用条件变量的`notify_one()`的线程, 很可能会在此前刚刚加锁和解锁过互斥锁, 以修改等待线程所等待的数据. 这意味着, 一旦`Condvar::wait()`方法解锁了互斥锁, 就可能立刻解除一个正在等待该互斥锁的通知线程的阻塞. 此时这两个线程就在赛跑: 等待的线程要进入睡眠, 而通知的线程要加锁和解锁互斥锁并通知条件变量. 如果通知的线程赢得了这场比赛, 等待的线程就会因为计数器已被增量而不会进入睡眠, 但通知的线程仍然会调用`wake_one()`. 这恰恰就是上面描述的有问题的情形, 它可能不必要地多唤醒一个正在等待的线程.

一个相对直接的解决方案是记录允许唤醒的线程数量(也就是允许从`Condvar::wait()`返回的数量). `notify_one`方法会把它加一, 而`wait`方法会在它不为零时尝试把它减一. 如果计数器为零, 它就可以(重新)进入睡眠, 而不是尝试重新锁住互斥锁并返回. (通知所有线程可以通过另一个专门用于`notify_all`的计数器来完成, 那个计数器从不减量.)

这种做法可行, 但带来一个新的, 更微妙的问题: 一次通知可能唤醒一个甚至还没有调用`Condvar::wait()`的线程, 包括它自己. 一次`Condvar::notify_one()`调用会增加应该被唤醒的线程数量, 并用`wake_one()`唤醒一个正在等待的线程. 然后, 如果另一个(甚至是同一个)线程在那之后, 在已经等待的那个线程有机会醒来之前调用了`Condvar::wait()`, 这个新开始等待的线程可能会看到一个待处理的通知, 并通过把计数器减到零把它认领掉, 立刻返回. 第一个正在等待的线程随后就会重新睡下去, 因为另一个线程已经把通知拿走了.

取决于用例, 这可能完全没问题, 也可能是个大问题, 导致某些线程永远无法取得进展.

> 注意: GNU libc的`pthread_cond_t`实现曾经受这个问题困扰. 在就POSIX规范是否允许这种做法进行了大量讨论之后, 这个问题最终随着2017年GNU libc 2.25的发布而解决, 那个版本包含了一个全新的条件变量实现.

在许多使用条件变量的场景中, 等待者抢走一个更早的通知是完全没问题的. 然而, 当实现一个供通用使用的条件变量, 而不是针对某一特定类型的用例时, 这种行为可能无法接受.

我们再一次不得不承认, 关于是否应该使用优化过的做法, 答案毫不意外地是"视情况而定".

> 注意: 有一些办法可以在避免虚假唤醒的同时避免这个问题, 但它们比其他做法要复杂得多. GNU libc新的条件变量所使用的方案是把等待者分成两组, 只允许第一组消费通知, 并在第一组没有等待者时交换两组. 这种做法的一个缺点不仅是算法的复杂性, 还有它显著增大了条件变量类型的大小, 因为它现在需要记录多得多的信息.

> 惊群问题(Thundering Herd Problem)
>
> 使用条件变量时可能遇到的另一个性能问题, 发生在使用`notify_all()`唤醒许多等待同一件事的线程时.
>
> 问题在于, 醒来之后, 所有这些线程都会立刻尝试锁住同一个互斥锁. 很可能只有一个线程会成功, 其他所有线程都不得不重新睡下去. 这种许多线程一拥而上争抢同一个资源, 浪费资源的问题被称为惊群问题(thundering herd problem).
>
> 说`Condvar::notify_all()`从根本上就是一种不值得为之优化的反模式(anti-pattern), 也并非没有道理. 条件变量的目的是解锁一个互斥锁, 并在被通知时重新锁住它, 所以一次通知不止一个线程也许永远不会带来什么好结果.
>
> 即便如此, 如果我们想针对这种情况做优化, 我们可以在支持类似futex的重排队(requeue)操作的操作系统上这么做, 比如Linux上的`FUTEX_REQUEUE`. (见第8章"Futex操作"一节.)
>
> 与其唤醒许多线程(其中除了一个之外, 其余的在意识到锁已经被拿走之后都会立刻重新睡下去), 我们可以把除一个之外的所有线程重排队, 使它们的futex等待操作不再等待条件变量的计数器, 而是开始等待互斥锁的状态.
>
> 重排队一个正在等待的线程并不会唤醒它. 事实上, 那个线程甚至不会知道自己已经被重排队了. 不幸的是, 这可能导致一些非常微妙的陷阱. 例如, 还记得三状态的互斥锁在被唤醒之后必须始终被锁到正确的状态("已加锁, 有等待者"), 以确保其他等待者不被遗忘吗? 这意味着我们不应该再在`Condvar::wait()`实现中使用常规的互斥锁加锁方法, 因为它可能把互斥锁设成错误的状态.
>
> 一个会重排队的条件变量实现需要存储一个指向等待线程所使用的互斥锁的指针. 否则, 通知方法就不知道应该把等待的线程重排队到哪个原子变量(互斥锁的状态)上. 这就是为什么条件变量通常不允许两个线程等待不同的互斥锁. 尽管许多条件变量实现并没有利用重排队, 但保持将来某个版本可以这样做的可能性是有用的.

## 读写锁(Reader-Writer Lock)

是时候实现一个读写锁了!

回忆一下, 与互斥锁不同, 读写锁支持两种加锁方式: 读加锁和写加锁, 有时也被称为共享加锁和独占加锁. 写加锁的行为与锁住互斥锁完全相同, 一次只允许一个锁, 而读加锁允许多个读者同时持有一个锁. 换句话说, 它与Rust中独占引用(`&mut T`)和共享引用(`&T`)的工作方式高度一致: 同一时刻只允许一个独占引用, 或者任意数量的共享引用处于活跃状态.

对我们的互斥锁, 我们只需要记录它是否被锁住. 然而, 对我们的读写锁, 我们还需要知道当前持有多少个(读)锁, 以确保写加锁只在所有读者都释放了它们的锁之后才发生.

我们从一个使用单个`AtomicU32`作为其状态的`RwLock`结构体开始. 我们会用它来表示当前已获取的读锁数量, 这样值为零就表示它未加锁. 为了表示写加锁状态, 我们使用一个特殊值`u32::MAX`.

```rust
pub struct RwLock<T> {
    /// 读者数量, 如果已写加锁则为u32::MAX.
    state: AtomicU32,
    value: UnsafeCell<T>,
}
```

对我们的`Mutex<T>`, 我们不得不把它的`Sync`实现限制为实现了`Send`的类型`T`, 以确保它不能用来把例如`Rc`发送到另一个线程. 对我们新的`RwLock<T>`, 我们额外还需要求`T`也实现`Sync`, 因为多个读者将能够同时访问数据:

```rust
unsafe impl<T> Sync for RwLock<T> where T: Send + Sync {}
```

由于我们的`RwLock`可以用两种不同的方式加锁, 我们将有两个独立的加锁函数, 每个都有自己的守卫类型:

```rust
impl<T> RwLock<T> {
    pub const fn new(value: T) -> Self {
        Self {
            state: AtomicU32::new(0), // 未加锁.
            value: UnsafeCell::new(value),
        }
    }

    pub fn read(&self) -> ReadGuard<T> {
        …
    }

    pub fn write(&self) -> WriteGuard<T> {
        …
    }
}

pub struct ReadGuard<'a, T> {
    rwlock: &'a RwLock<T>,
}

pub struct WriteGuard<'a, T> {
    rwlock: &'a RwLock<T>,
}
```

写守卫的行为应该像一个独占引用(`&mut T`), 为此我们为它同时实现`Deref`和`DerefMut`:

```rust
impl<T> Deref for WriteGuard<'_, T> {
    type Target = T;
    fn deref(&self) -> &T {
        unsafe { &*self.rwlock.value.get() }
    }
}

impl<T> DerefMut for WriteGuard<'_, T> {
    fn deref_mut(&mut self) -> &mut T {
        unsafe { &mut *self.rwlock.value.get() }
    }
}
```

然而, 读守卫只应实现`Deref`, 不应实现`DerefMut`, 因为它对数据没有独占访问权, 这使得它的行为像一个共享引用(`&T`):

```rust
impl<T> Deref for ReadGuard<'_, T> {
    type Target = T;
    fn deref(&self) -> &T {
        unsafe { &*self.rwlock.value.get() }
    }
}
```

既然我们已经把这些样板代码都解决了, 那就进入有趣的部分: 加锁和解锁.

要读加锁我们的`RwLock`, 我们必须把状态加一, 但只有在它还没有被写加锁的情况下才这么做. 我们会用一个比较并交换循环(见第2章"比较并交换操作"一节)来完成这件事. 如果状态是`u32::MAX`, 意味着`RwLock`已被写加锁, 我们就用一次`wait()`操作进入睡眠, 稍后再试.

```rust
pub fn read(&self) -> ReadGuard<T> {
    let mut s = self.state.load(Relaxed);
    loop {
        if s < u32::MAX {
            assert!(s != u32::MAX - 1, "too many readers");
            match self.state.compare_exchange_weak(
                s, s + 1, Acquire, Relaxed
            ) {
                Ok(_) => return ReadGuard { rwlock: self },
                Err(e) => s = e,
            }
        }
        if s == u32::MAX {
            wait(&self.state, u32::MAX);
            s = self.state.load(Relaxed);
        }
    }
}
```

写加锁更简单; 我们只需要把状态从零改成`u32::MAX`, 或者在它已经加锁时`wait()`:

```rust
pub fn write(&self) -> WriteGuard<T> {
    while let Err(s) = self.state.compare_exchange(
        0, u32::MAX, Acquire, Relaxed
    ) {
        // 已经加锁时进行等待.
        wait(&self.state, s);
    }
    WriteGuard { rwlock: self }
}
```

注意, 已加锁的`RwLock`的确切状态值会变化, 而`wait()`操作却期望我们给它一个确切的值来与状态比较. 这就是为什么我们把比较并交换操作的返回值用于`wait()`操作.

解锁一个读者涉及把状态减一. 最终解锁`RwLock`的那个读者, 也就是把状态从一改成零的那个, 负责唤醒一个正在等待的写者(如果有的话).

只唤醒一个线程就够了, 因为我们知道此时不可能有任何等待的读者. 一个读者在已读加锁的`RwLock`上等待根本没有理由.

```rust
impl<T> Drop for ReadGuard<'_, T> {
    fn drop(&mut self) {
        if self.rwlock.state.fetch_sub(1, Release) == 1 {
            // 唤醒一个正在等待的写者(如果有的话).
            wake_one(&self.rwlock.state);
        }
    }
}
```

写者必须把状态重置为零来解锁, 之后它应该唤醒一个正在等待的写者或者所有正在等待的读者.

我们不知道正在等待的是读者还是写者, 也没有办法只唤醒写者或只唤醒读者. 所以, 我们干脆唤醒所有线程:

```rust
impl<T> Drop for WriteGuard<'_, T> {
    fn drop(&mut self) {
        self.rwlock.state.store(0, Release);
        // 唤醒所有正在等待的读者和写者.
        wake_all(&self.rwlock.state);
    }
}
```

就这样! 我们构建了一个非常简单但完全可用的读写锁. 是时候修几个问题了.

### 避免写者忙循环(Avoiding Busy-Looping Writers)

我们实现中的一个问题是, 写加锁可能会导致意外的忙循环.

如果我们有一个`RwLock`, 有许多读者反复地加锁和解锁它, 锁的状态可能会不断变化, 快速地上下起伏. 对我们的`write`方法来说, 这导致锁状态在比较并交换操作和随后的`wait()`操作之间发生变化的可能性很高, 尤其是当`wait()`操作直接实现为一次(相对较慢的)系统调用时. 这意味着`wait()`操作会经常立刻返回, 即使锁从来没有被解锁过; 它只是读者的数量与预期不同而已.

一个解决方案可以是给写者使用另一个不同的`AtomicU32`来等待, 并且只在我们确实想唤醒一个写者时才改变那个原子变量的值.

让我们试试看, 给我们的`RwLock`添加一个新的`writer_wake_counter`字段:

```rust
pub struct RwLock<T> {
    /// 读者数量, 如果已写加锁则为u32::MAX.
    state: AtomicU32,
    /// 递增以唤醒写者.
    writer_wake_counter: AtomicU32, // 新增!
    value: UnsafeCell<T>,
}

impl<T> RwLock<T> {
    pub const fn new(value: T) -> Self {
        Self {
            state: AtomicU32::new(0),
            writer_wake_counter: AtomicU32::new(0), // 新增!
            value: UnsafeCell::new(value),
        }
    }

    …
}
```

`read`方法保持不变, 但`write`方法现在需要改为等待新的原子变量. 为了确保我们不会在发现`RwLock`已被读加锁和真正进入睡眠之间错过任何通知, 我们会使用一个与我们实现条件变量时所用模式类似的模式: 在检查我们是否仍然想睡之前, 先检查`writer_wake_counter`:

```rust
pub fn write(&self) -> WriteGuard<T> {
    while self.state.compare_exchange(
        0, u32::MAX, Acquire, Relaxed
    ).is_err() {
        let w = self.writer_wake_counter.load(Acquire);
        if self.state.load(Relaxed) != 0 {
            // 如果RwLock仍然被锁着就等待, 但只在
            // 自我们检查以来没有出现过唤醒信号的情况下.
            wait(&self.writer_wake_counter, w);
        }
    }
    WriteGuard { rwlock: self }
}
```

`writer_wake_counter`的获取加载操作将与一个释放增量操作构成先行发生关系, 后者在解锁状态之后, 唤醒一个正在等待的写者之前立刻执行:

```rust
impl<T> Drop for ReadGuard<'_, T> {
    fn drop(&mut self) {
        if self.rwlock.state.fetch_sub(1, Release) == 1 {
            self.rwlock.writer_wake_counter.fetch_add(1, Release); // 新增!
            wake_one(&self.rwlock.writer_wake_counter); // 已改动!
        }
    }
}
```

这个先行发生关系确保`write`方法不可能在观察到递增后的`writer_wake_counter`值之后, 又观察到尚未减量的状态值. 否则, 写加锁的线程可能会在错过唤醒调用的同时断定`RwLock`仍然被锁着.

和之前一样, 写解锁应该唤醒一个正在等待的写者或者所有正在等待的读者. 由于我们仍然不知道正在等待的是写者还是读者, 我们必须同时唤醒一个正在等待的写者(通过`wake_one`)和所有正在等待的读者(使用`wake_all`):

```rust
impl<T> Drop for WriteGuard<'_, T> {
    fn drop(&mut self) {
        self.rwlock.state.store(0, Release);
        self.rwlock.writer_wake_counter.fetch_add(1, Release); // 新增!
        wake_one(&self.rwlock.writer_wake_counter); // 新增!
        wake_all(&self.rwlock.state);
    }
}
```

> 注意: 在某些操作系统上, 唤醒操作背后的那个操作会返回它唤醒的线程数量. 它报告的数目可能比实际被唤醒的线程数少(因为存在被虚假唤醒的线程), 但它的返回值作为一项优化仍然有用. 例如, 在上面的`drop`实现中, 如果`wake_one()`操作能表明它确实唤醒了一个线程, 我们就可以跳过`wake_all()`调用.

### 避免写者饥饿(Avoiding Writer Starvation)

`RwLock`的一个常见用例是有许多频繁的读者, 但只有很少(通常只有一个)不频繁的写者的情形. 例如, 一个线程可能负责读取某些传感器输入, 或者定期下载许多其他线程都需要使用的新数据.

在这种情况下, 我们很快就会遇到一个称为写者饥饿(writer starvation)的问题: 写者永远没有机会锁住`RwLock`, 因为总有读者在周围, 让它一直处于读加锁状态.

这个问题的一个解决方案是, 在有写者等待时阻止任何新的读者获取锁, 即使`RwLock`仍然处于读加锁状态. 这样, 所有新的读者都将不得不等到写者轮到它为止, 从而确保读者能获得写者想要分享的最新数据.

让我们来实现它.

为此, 我们需要记录是否有任何等待的写者. 为了在状态变量中为这一信息腾出空间, 我们可以把读者数量乘以2, 并在有写者等待的情况下加1. 这意味着状态6或7都表示有三个活跃读锁的情形: 6表示没有等待的写者, 7表示有等待的写者.

如果我们把`u32::MAX`(一个奇数)保留为写加锁状态, 那么读者在状态为奇数时就必须等待, 而在状态为偶数时可以自由地通过给它加二来获取读锁.

```rust
pub struct RwLock<T> {
    /// 读锁数量乘以二, 如果有写者在等待则再加一.
    /// 如果已写加锁则为u32::MAX.
    ///
    /// 这意味着读者可以在状态为偶数时获取锁,
    /// 但在状态为奇数时需要阻塞.
    state: AtomicU32,
    /// 递增以唤醒写者.
    writer_wake_counter: AtomicU32,
    value: UnsafeCell<T>,
}
```

我们将不得不改动`read`方法中的两个`if`语句, 不再把状态与`u32::MAX`比较, 而是检查状态是偶数还是奇数. 我们还需要修改`assert`语句中的上界, 并确保我们是通过加二而不是加一来加锁.

```rust
pub fn read(&self) -> ReadGuard<T> {
    let mut s = self.state.load(Relaxed);
    loop {
        if s % 2 == 0 { // 偶数.
            assert!(s != u32::MAX - 2, "too many readers");
            match self.state.compare_exchange_weak(
                s, s + 2, Acquire, Relaxed
            ) {
                Ok(_) => return ReadGuard { rwlock: self },
                Err(e) => s = e,
            }
        }
        if s % 2 == 1 { // 奇数.
            wait(&self.state, s);
            s = self.state.load(Relaxed);
        }
    }
}
```

我们的`write`方法则必须经历更大的改动. 我们会像上面的`read`方法那样使用一个比较并交换循环. 如果状态是0或1, 意味着`RwLock`未加锁, 我们就尝试把状态改成`u32::MAX`来写加锁. 否则, 我们就得等待. 不过, 在这么做之前, 我们需要确保状态是奇数, 以阻止新的读者获取锁. 在确保状态为奇数之后, 我们等待`writer_wake_counter`变量, 同时确保锁在此期间没有被解锁.

用代码表示, 就是这样:

```rust
pub fn write(&self) -> WriteGuard<T> {
    let mut s = self.state.load(Relaxed);
    loop {
        // 如果未加锁, 就尝试加锁.
        if s <= 1 {
            match self.state.compare_exchange(
                s, u32::MAX, Acquire, Relaxed
            ) {
                Ok(_) => return WriteGuard { rwlock: self },
                Err(e) => { s = e; continue; }
            }
        }

        // 通过确保状态为奇数来阻止新的读者.
        if s % 2 == 0 {
            match self.state.compare_exchange(
                s, s + 1, Relaxed, Relaxed
            ) {
                Ok(_) => {}
                Err(e) => { s = e; continue; }
            }
        }

        // 如果它仍然被锁着, 就等待.
        let w = self.writer_wake_counter.load(Acquire);
        s = self.state.load(Relaxed);
        if s >= 2 {
            wait(&self.writer_wake_counter, w);
            s = self.state.load(Relaxed);
        }
    }
}
```

由于我们现在记录了是否有任何等待的写者, 读解锁现在可以在不必要时跳过`wake_one()`调用:

```rust
impl<T> Drop for ReadGuard<'_, T> {
    fn drop(&mut self) {
        // 把状态减二, 以移除一个读锁.
        if self.rwlock.state.fetch_sub(2, Release) == 3 {
            // 如果我们是从 3 减到 1, 那就意味着
            // RwLock现在未加锁 _并且_ 有一个
            // 等待的写者, 我们要唤醒它.
            self.rwlock.writer_wake_counter.fetch_add(1, Release);
            wake_one(&self.rwlock.writer_wake_counter);
        }
    }
}
```

在写加锁期间(状态为`u32::MAX`), 我们不记录任何关于是否有线程在等待的信息. 所以, 我们没有新的信息可用于写解锁, 它将保持不变:

```rust
impl<T> Drop for WriteGuard<'_, T> {
    fn drop(&mut self) {
        self.rwlock.state.store(0, Release);
        self.rwlock.writer_wake_counter.fetch_add(1, Release);
        wake_one(&self.rwlock.writer_wake_counter);
        wake_all(&self.rwlock.state);
    }
}
```

对于一个针对"频繁读, 不频繁写"用例优化的读写锁来说, 这是完全可以接受的, 因为写加锁(因而写解锁)很少发生.

然而, 对于一个更通用的读写锁, 进一步优化绝对是值得的, 以便让写加锁和写解锁的性能接近一个高效的3状态互斥锁. 这就留给读者作为有趣的练习了.

## 小结(Summary)

- `atomic-wait` crate提供了基础的类似futex的功能, 它在(较新版本的)所有主流操作系统上都能工作.
- 一个最小的互斥锁实现只需要两个状态, 就像我们在第4章中的`SpinLock`那样.
- 一个更高效的互斥锁会记录是否有任何等待的线程, 这样它就能避免一次不必要的唤醒操作.
- 在进入睡眠之前自旋在某些情况下可能是有益的, 但它严重依赖于具体情形, 操作系统和硬件.
- 一个最小的条件变量只需要一个通知计数器, `Condvar::wait`必须在解锁互斥锁前后都检查它.
- 条件变量可以记录等待线程的数量, 以避免不必要的唤醒操作.
- 避免`Condvar::wait`的虚假唤醒可能很棘手, 需要额外的簿记.
- 一个最小的读写锁只需要一个原子计数器作为其状态.
- 可以用一个额外的原子变量来独立于读者唤醒写者.
- 要避免写者饥饿, 需要额外的状态来让等待的写者优先于新的读者.

