# 第5章 构建我们自己的通道

通道可用于在线程之间发送数据, 并且有许多变体. 有些通道只能在恰好一个发送者和一个接收者之间使用, 而另一些可以从任意数量的线程发送, 甚至允许多个接收者. 有些通道是阻塞的(blocking), 这意味着接收(有时还包括发送)是一个阻塞操作, 会让你的线程睡眠, 直到该操作可以完成. 有些通道针对吞吐量(throughput)做了优化, 而另一些则针对低延迟(latency)做了优化. 变体无穷无尽, 也没有一种放之四海而皆准的版本能适合所有使用场景.

在本章中, 我们将实现几个相对简单的通道, 这不仅是为了探索原子操作的更多应用, 也是为了更多地了解如何把我们的需求和假设表达在Rust的类型系统中.

## 基于互斥锁的简单通道(A Simple Mutex-Based Channel)

一个基本的通道实现并不需要任何关于原子操作的知识. 我们可以取一个`VecDeque`, 它基本上就是一个允许在两端高效地添加和删除元素的`Vec`, 并用一个`Mutex`保护它, 以允许多个线程访问它. 然后我们把`VecDeque`当作一个数据队列来用, 这些数据通常被称为消息(message), 它们已经被发送但尚未被接收. 任何想要发送消息的线程都可以简单地把它添加到队列的尾部, 而任何想要接收消息的线程只需要从队列的头部取出一个即可.

还差一样东西, 用来让接收操作变成阻塞的: 一个`Condvar`(见第1章的"条件变量"), 用于通知正在等待的接收者有一条新消息.

这样的实现可以非常短, 也相对直观, 如下所示:

```rust
pub struct Channel<T> {
    queue: Mutex<VecDeque<T>>,
    item_ready: Condvar,
}

impl<T> Channel<T> {
    pub fn new() -> Self {
        Self {
            queue: Mutex::new(VecDeque::new()),
            item_ready: Condvar::new(),
        }
    }

    pub fn send(&self, message: T) {
        self.queue.lock().unwrap().push_back(message);
        self.item_ready.notify_one();
    }

    pub fn receive(&self) -> T {
        let mut b = self.queue.lock().unwrap();
        loop {
            if let Some(message) = b.pop_front() {
                return message;
            }
            b = self.item_ready.wait(b).unwrap();
        }
    }
}
```

注意, 我们不必使用任何原子操作或`unsafe`代码, 也不必考虑`Send`或`Sync` trait. 编译器理解`Mutex`的接口以及该类型所提供的保证, 并且会隐式地理解: 如果`Mutex<T>`和`Condvar`都能在线程之间安全地共享, 那么我们的`Channel<T>`也可以.

我们的`send`函数锁住互斥锁, 把新消息压入队列的尾部, 并在解锁队列之后, 借助条件变量直接通知一个可能正在等待的接收者.

`receive`函数同样锁住互斥锁, 从队列的头部弹出下一条消息, 但如果还没有可用的消息, 它就会使用条件变量来等待.

> 注意: 请记住, `Condvar::wait`方法在等待时会解锁`Mutex`, 并在返回之前重新锁住它. 所以, 我们的`receive`函数在等待期间并不会一直持有互斥锁.

虽然这个通道在使用上非常灵活, 因为它允许任意数量的发送和接收线程, 但在许多情况下, 它的实现远非最优. 即使有大量消息已经准备好被接收, 任何一次发送或接收操作都会短暂地阻塞其他所有发送或接收操作, 因为它们都必须锁住同一个互斥锁. 如果`VecDeque::push`需要扩容`VecDeque`的容量, 那么所有发送和接收线程都必须等待那一个线程完成重新分配, 这在某些情况下可能是无法接受的.

另一个可能不受欢迎的特性是, 这个通道的队列可能会无界增长. 没有什么能阻止发送者以高于接收者处理速度的速率持续发送新消息.

## 不安全的一次性通道(An Unsafe One-Shot Channel)

通道的使用场景几乎无穷无尽. 不过, 在本章剩下的部分中, 我们将聚焦于一类特定的使用场景: 从一个线程向另一个线程发送恰好一条消息. 为这种使用场景设计的通道通常被称为一次性通道(one-shot channel).

我们可以拿上面那个基于`Mutex<VecDeque>`的实现, 把`VecDeque`换成一个`Option`, 从而有效地把队列的容量缩减为恰好一条消息. 这样可以避免内存分配, 但仍然会有一些与使用`Mutex`相同的缺点. 我们可以用原子操作从头构建自己的一次性通道来避免这些问题.

首先, 让我们构建一个一次性通道的最小实现, 而不在其接口上花太多心思. 在本章后面, 我们将探索改进其接口的方法, 以及如何与Rust的类型系统配合, 为通道的使用者提供愉快的体验.

我们起步所需的工具基本上与我们在`SpinLock<T>`(来自第4章)中使用的相同: 一个`UnsafeCell`用于存储, 以及一个`AtomicBool`用于指示其状态. 在这个例子中, 我们用这个原子布尔值来指示消息是否已经可以被消费.

在消息被发送之前, 通道是"空的", 还不包含任何类型为`T`的消息. 我们可以在单元格里使用`Option<T>`来表示`T`的缺席. 不过, 那可能会浪费宝贵的内存空间, 因为我们的原子布尔值已经告诉我们是否有消息了. 取而代之, 我们可以使用`std::mem::MaybeUninit<T>`, 它本质上是`Option<T>`的一个最基础的`unsafe`版本: 它要求使用者手动跟踪它是否已经初始化, 并且几乎它的整个接口都是`unsafe`的, 因为它无法执行自己的检查.

把这一切放在一起, 我们用下面这个结构体定义开始第一次尝试:

```rust
use std::mem::MaybeUninit;

pub struct Channel<T> {
    message: UnsafeCell<MaybeUninit<T>>,
    ready: AtomicBool,
}
```

就像我们的`SpinLock<T>`一样, 我们需要告诉编译器, 我们的通道在线程之间共享是安全的, 或者至少只要`T`是`Send`就是安全的:

```rust
unsafe impl<T> Sync for Channel<T> where T: Send {}
```

一个新的通道是空的, `ready`被设为`false`, 而`message`保持未初始化:

```rust
impl<T> Channel<T> {
    pub const fn new() -> Self {
        Self {
            message: UnsafeCell::new(MaybeUninit::uninit()),
            ready: AtomicBool::new(false),
        }
    }

    …
}
```

要发送一条消息, 首先需要把它存进单元格, 之后我们可以通过把`ready`标志设为`true`, 把这条消息释放给接收者. 试图这样做不止一次会是危险的, 因为在设置`ready`标志之后, 接收者可能随时读取这条消息, 这就可能与第二次发送消息的尝试发生竞争. 目前, 我们通过把这个方法标记为`unsafe`并给使用者留一条注释, 把这一责任交给使用者:

```rust
/// 安全性: 只调用一次!
pub unsafe fn send(&self, message: T) {
    (*self.message.get()).write(message);
    self.ready.store(true, Release);
}
```

在上面的代码片段中, 我们使用`UnsafeCell::get`方法获取一个指向`MaybeUninit<T>`的指针, 并`unsafe`地解引用它来调用`MaybeUninit::write`对其进行初始化. 如果被误用, 这可能导致未定义行为, 但我们已经把这个责任推给了调用者.

对于内存排序, 我们需要使用释放排序, 因为原子存储有效地把消息释放给了接收者. 这确保了如果接收线程以获取排序从`self.ready`加载到`true`, 那么从该线程的视角来看, 消息的初始化已经完成.

对于接收, 我们暂时不去操心提供阻塞式接口. 取而代之, 我们提供两个方法: 一个用于检查是否有可用的消息, 另一个用于接收它. 如果使用者想要阻塞, 那就得由他们自己使用线程停放(见第1章的"线程停放")之类的机制.

这是补全这个版本通道的最后两个方法:

```rust
pub fn is_ready(&self) -> bool {
    self.ready.load(Acquire)
}

/// 安全性: 只调用一次,
/// 并且只在is_ready()返回true之后调用!
pub unsafe fn receive(&self) -> T {
    (*self.message.get()).assume_init_read()
}
```

`is_ready`方法总是可以安全地调用, 而`receive`方法使用了`MaybeUninit::assume_init_read()`, 它`unsafe`地假定该值已经初始化, 并且它不会被用来产生非`Copy`对象的多个副本. 就像`send`一样, 我们干脆通过把函数本身标记为`unsafe`, 把这个问题变成使用者的问题.

结果是一个技术上可用的通道, 但它笨拙且总体上令人失望. 如果使用得当, 它确实做到了它该做的事, 但有许多微妙的误用方式.

多次调用`send`可能导致数据竞争, 因为第二个发送者会在接收者可能正试图读取第一条消息时覆盖数据. 即使接收被正确地同步了, 从多个线程调用`send`也可能导致两个线程同时尝试写入单元格, 这同样会导致数据竞争. 另外, 多次调用`receive`会产生消息的两个副本, 即使`T`没有实现`Copy`, 因而不能被安全地复制.

一个更微妙的问题是, 我们的通道缺少`Drop`实现. `MaybeUninit`类型不跟踪它是否已经初始化, 因此当它被`drop`时不会自动`drop`其内容. 这意味着如果一条消息被发送但从未被接收, 这条消息将永远不会被`drop`. 这并非不健全(unsound), 但仍然是要避免的. 虽然泄漏在Rust中普遍被认为是安全的, 但通常只有在作为另一次泄漏的后果时才是可接受的. 例如, 泄漏一个`Vec`也会泄漏它的内容, 但正常使用`Vec`并不会导致任何泄漏.

既然我们把一切都交给了使用者负责, 那么这迟早会导致一场不幸的事故.

## 通过运行时检查保证安全(Safety Through Runtime Checks)

为了提供一个更安全的接口, 我们可以添加一些检查, 让误用导致带有清晰消息的panic, 这比未定义行为好得多.

先从在消息就绪之前调用`receive`的问题开始. 这个问题处理起来很简单, 我们所要做的就是在尝试读取消息之前, 让`receive`方法校验`ready`标志:

```rust
/// 如果还没有可用的消息, 则panic.
///
/// 提示: 先用`is_ready`检查.
///
/// 安全性: 只调用一次!
pub unsafe fn receive(&self) -> T {
    if !self.ready.load(Acquire) {
        panic!("no message available!");
    }
    (*self.message.get()).assume_init_read()
}
```

这个函数仍然是`unsafe`的, 因为使用者仍然有责任不把这个函数调用超过一次, 但没能先检查`is_ready()`不再会导致未定义行为.

由于我们现在在`receive`方法内部对`ready`标志做了一次获取加载, 提供了必要的同步, 我们可以把`is_ready`中那次加载的内存排序降为`Relaxed`, 因为它现在只用于指示性的目的:

```rust
pub fn is_ready(&self) -> bool {
    self.ready.load(Relaxed)
}
```

> 注意: 请记住, `ready`上的总体修改顺序(total modification order)(见第3章的"放宽排序")保证了在`is_ready`从中加载到`true`之后, `receive`也会看到`true`. 无论`is_ready`中使用哪种内存排序, 都不可能出现`is_ready`返回`true`而`receive()`仍然panic的情况.

下一个要解决的问题是多次调用`receive`时会发生什么. 我们也可以在`receive`方法中把`ready`标志设回`false`, 从而轻松地让这种情况也导致panic, 像这样:

```rust
/// 如果还没有可用的消息,
/// 或者消息已经被消费, 则panic.
///
/// 提示: 先用`is_ready`检查.
pub fn receive(&self) -> T {
    if !self.ready.swap(false, Acquire) {
        panic!("no message available!");
    }
    // 安全性: 我们刚刚已经检查过(并重置了)ready标志.
    unsafe { (*self.message.get()).assume_init_read() }
}
```

我们只是把加载换成了交换为`false`, 然后`receive`方法就突然在任何情况下都完全安全了. 这个函数不再被标记为`unsafe`. 与其让使用者对一切负责, 现在由我们来为`unsafe`代码负责, 这让使用者轻松了不少.

对于`send`, 情况要稍微复杂一些. 为了防止多个`send`调用同时访问这个单元格, 我们需要知道是否已经有另一个`send`调用开始了. `ready`标志只告诉我们另一个`send`调用是否已经结束, 所以它不够用.

让我们再加第二个标志, 名为`in_use`, 用来指示这个通道是否已经被投入使用:

```rust
pub struct Channel<T> {
    message: UnsafeCell<MaybeUninit<T>>,
    in_use: AtomicBool, // 新增!
    ready: AtomicBool,
}

impl<T> Channel<T> {
    pub const fn new() -> Self {
        Self {
            message: UnsafeCell::new(MaybeUninit::uninit()),
            in_use: AtomicBool::new(false), // 新增!
            ready: AtomicBool::new(false),
        }
    }

    …
}
```

现在我们所要做的就是在`send`方法中访问单元格之前把`in_use`设为`true`, 如果它已经被另一次调用设置过, 就panic:

```rust
/// 当尝试发送多于一条消息时panic.
pub fn send(&self, message: T) {
    if self.in_use.swap(true, Relaxed) {
        panic!("can't send more than one message!");
    }
    unsafe { (*self.message.get()).write(message) };
    self.ready.store(true, Release);
}
```

我们可以对这个原子交换操作使用放宽内存排序, 因为`in_use`的总体修改顺序(见第3章的"放宽排序")保证了在`in_use`上只会有一个交换操作返回`false`, 而这是`send`唯一会尝试访问单元格的情况.

我们现在有了一个完全安全的接口, 但仍然还剩一个问题. 最后这个遗留问题出现在发送一条从未被接收的消息时: 它永远不会被`drop`. 虽然这不会导致未定义行为, 并且在safe代码中是允许的, 但这绝对是应该避免的.

由于我们在`receive`方法中重置了`ready`标志, 解决这个问题很容易: `ready`标志指示单元格中是否有一条尚未被接收的消息需要被`drop`.

在`Channel`的`Drop`实现中, 我们不需要用原子操作来检查这个原子`ready`标志, 因为一个对象只有在完全归某个线程所有, 并且没有任何未结束的借用时, 才会被那个线程`drop`. 这意味着我们可以使用`AtomicBool::get_mut`方法, 它接受一个独占引用(`&mut self`), 从而证明原子访问是不必要的. 对于`UnsafeCell`也是一样, 通过`UnsafeCell::get_mut`.

利用这一点, 这里是我们这个完全安全且不会泄漏的通道的最后一块拼图:

```rust
impl<T> Drop for Channel<T> {
    fn drop(&mut self) {
        if *self.ready.get_mut() {
            unsafe { self.message.get_mut().assume_init_drop() }
        }
    }
}
```

让我们试一试!

由于我们的`Channel`(还)没有提供阻塞式接口, 我们将手动使用线程停放来等待消息. 只要还没有消息就绪, 接收线程就会自己`park()`, 而发送线程在发送了东西之后会`unpark()`接收者.

下面是一个完整的测试程序, 它通过我们的`Channel`把一个字符串字面量`"hello world!"`从第二个线程发回主线程:

```rust
fn main() {
    let channel = Channel::new();
    let t = thread::current();
    thread::scope(|s| {
        s.spawn(|| {
            channel.send("hello world!");
            t.unpark();
        });
        while !channel.is_ready() {
            thread::park();
        }
        assert_eq!(channel.receive(), "hello world!");
    });
}
```

这个程序可以编译, 运行, 并干净地退出, 表明我们的`Channel`按预期工作.

如果我们把`send`那一行复制一份, 还能看到我们的安全检查之一发挥作用, 程序运行时会产生下面这条panic消息:

```text
thread '<unnamed>' panicked at 'can't send more than one message!', src/main.rs
```

虽然一个panic的程序并不好, 但让程序可靠地panic, 远比让它接近未定义行为的潜在恐怖要好得多.

### 为通道状态使用单个原子操作(Using a Single Atomic for the Channel State)

如果你对实现通道还意犹未尽, 这里有一个微妙的变体, 它可以节省一个字节的内存.

我们不使用两个独立的原子布尔值来表示通道的状态, 而是用一个`AtomicU8`来表示全部四种状态. 我们不再原子地交换布尔值, 而是必须使用`compare_exchange`来原子地检查通道是否处于预期的状态, 并把它改成另一种状态.

```rust
const EMPTY: u8 = 0;
const WRITING: u8 = 1;
const READY: u8 = 2;
const READING: u8 = 3;

pub struct Channel<T> {
    message: UnsafeCell<MaybeUninit<T>>,
    state: AtomicU8,
}

unsafe impl<T: Send> Sync for Channel<T> {}

impl<T> Channel<T> {
    pub const fn new() -> Self {
        Self {
            message: UnsafeCell::new(MaybeUninit::uninit()),
            state: AtomicU8::new(EMPTY),
        }
    }

    pub fn send(&self, message: T) {
        if self.state.compare_exchange(
            EMPTY, WRITING, Relaxed, Relaxed
        ).is_err() {
            panic!("can't send more than one message!");
        }
        unsafe { (*self.message.get()).write(message) };
        self.state.store(READY, Release);
    }

    pub fn is_ready(&self) -> bool {
        self.state.load(Relaxed) == READY
    }

    pub fn receive(&self) -> T {
        if self.state.compare_exchange(
            READY, READING, Acquire, Relaxed
        ).is_err() {
            panic!("no message available!");
        }
        unsafe { (*self.message.get()).assume_init_read() }
    }
}

impl<T> Drop for Channel<T> {
    fn drop(&mut self) {
        if *self.state.get_mut() == READY {
            unsafe { self.message.get_mut().assume_init_drop() }
        }
    }
}
```

## 通过类型保证安全(Safety Through Types)

虽然我们已经成功地保护了`Channel`的使用者免受未定义行为, 但如果他们不小心用错, 仍然有panic的风险. 理想情况下, 编译器会检查正确的用法, 并在程序甚至还没运行之前就指出误用.

让我们来看看不止一次调用`send`或`receive`的问题.

为了防止一个函数被调用不止一次, 我们可以让它按值接收一个参数, 对于非`Copy`类型, 这会消耗掉那个对象. 一个对象被消耗, 或者说被移动之后, 它就从调用者那里消失了, 从而防止它被再次使用.

把调用`send`或`receive`的能力各自表示为一个单独的(非`Copy`)类型, 并在执行操作时消耗掉那个对象, 我们就能确保每个操作只能发生一次.

这就引出了下面的接口设计: 不再使用单个`Channel`类型, 而是用一对`Sender`和`Receiver`来表示一个通道, 它们各自有一个按值接收`self`的方法:

```rust
pub fn channel<T>() -> (Sender<T>, Receiver<T>) { … }
pub struct Sender<T> { … }
pub struct Receiver<T> { … }

impl<T> Sender<T> {
    pub fn send(self, message: T) { … }
}

impl<T> Receiver<T> {
    pub fn is_ready(&self) -> bool { … }
    pub fn receive(self) -> T { … }
}
```

使用者可以通过调用`channel()`来创建一个通道, 它会给他们一个`Sender`和一个`Receiver`. 他们可以自由地传递这些对象, 把它们移动到另一个线程, 等等. 但是, 他们无法得到其中任何一个的多个副本, 这就保证了`send`和`receive`各自只能被调用一次.

要实现这一点, 我们需要为`UnsafeCell`和`AtomicBool`找个地方. 之前我们只有一个包含这些字段的结构体, 但现在我们有两个独立的结构体, 其中任何一个都可能比另一个存活得更久.

由于发送者和接收者需要共享这些变量的所有权, 我们将使用一个`Arc`(见第1章的"引用计数")来为我们提供一个引用计数的共享分配, 并在其中存储共享的`Channel`对象. 如下列代码所示, `Channel`类型不必是公开的, 因为它的存在只是一个与使用者无关的实现细节.

```rust
pub struct Sender<T> {
    channel: Arc<Channel<T>>,
}

pub struct Receiver<T> {
    channel: Arc<Channel<T>>,
}

struct Channel<T> { // 不再是`pub`
    message: UnsafeCell<MaybeUninit<T>>,
    ready: AtomicBool,
}

unsafe impl<T> Sync for Channel<T> where T: Send {}
```

和之前一样, 我们在`T`是`Send`的条件下为`Channel<T>`实现`Sync`, 以允许它跨线程使用.

注意, 我们不再像之前的通道实现那样需要`in_use`这个原子布尔值了. 它只被`send`用来检查自己没有被调用不止一次, 而现在这一点由类型系统静态地保证了.

用来创建通道和发送者-接收者对的`channel`函数, 看起来与我们之前的`Channel::new`函数相似, 区别在于它把`Channel`包进一个`Arc`, 并把这个`Arc`和它的一个克隆分别包进`Sender`和`Receiver`类型:

```rust
pub fn channel<T>() -> (Sender<T>, Receiver<T>) {
    let a = Arc::new(Channel {
        message: UnsafeCell::new(MaybeUninit::uninit()),
        ready: AtomicBool::new(false),
    });

    (Sender { channel: a.clone() }, Receiver { channel: a })
}
```

`send`, `is_ready`和`receive`方法与之前实现的基本相同, 只有几处不同:

- 它们现在被移动到各自所属的类型上, 这样只有(唯一的那个)发送者可以发送, 只有(唯一的那个)接收者可以接收.
- `send`和`receive`现在按值接收`self`而不是按引用, 以确保它们各自只能被调用一次.
- `send`不再会panic, 因为它的前提条件(只被调用一次)现在已由静态方式保证.

所以, 它们现在看起来像这样:

```rust
impl<T> Sender<T> {
    /// 这永远不会panic. :)
    pub fn send(self, message: T) {
        unsafe { (*self.channel.message.get()).write(message) };
        self.channel.ready.store(true, Release);
    }
}

impl<T> Receiver<T> {
    pub fn is_ready(&self) -> bool {
        self.channel.ready.load(Relaxed)
    }

    pub fn receive(self) -> T {
        if !self.channel.ready.swap(false, Acquire) {
            panic!("no message available!");
        }
        unsafe { (*self.channel.message.get()).assume_init_read() }
    }
}
```

`receive`函数仍然可能panic, 因为使用者仍然可能在`is_ready()`返回`true`之前就调用它. 它仍然使用`swap`来把`ready`标志设回`false`(而不只是`load`), 以便`Channel`的`Drop`实现知道是否有一条未读取的消息需要被`drop`.

那个`Drop`实现与我们之前实现的完全相同:

```rust
impl<T> Drop for Channel<T> {
    fn drop(&mut self) {
        if *self.ready.get_mut() {
            unsafe { self.message.get_mut().assume_init_drop() }
        }
    }
}
```

当`Sender<T>`或`Receiver<T>`被`drop`时, `Arc<Channel<T>>`的`Drop`实现会减少那块分配的引用计数器. 当第二个被`drop`时, 计数器归零, `Channel<T>`自身随之被`drop`. 这会调用我们上面的`Drop`实现, 在其中如果有一条已发送但未接收的消息, 我们就可以`drop`它.

让我们试一试:

```rust
fn main() {
    thread::scope(|s| {
        let (sender, receiver) = channel();
        let t = thread::current();
        s.spawn(move || {
            sender.send("hello world!");
            t.unpark();
        });

        while !receiver.is_ready() {
            thread::park();
        }

        assert_eq!(receiver.receive(), "hello world!");
    });
}
```

我们仍然必须手动使用线程停放来等待一条消息, 这有点不方便, 但我们稍后会处理这个问题.

到目前为止, 我们的目标是至少让一种形式的误用在编译期变得不可能. 与上次不同, 试图发送两次不会产生一个会panic的程序, 而是根本不会产生一个有效的程序. 如果我们给上面那个能正常工作的程序再加一个`send`调用, 编译器现在就会抓住这个问题, 并耐心地告诉我们错在哪里:

```text
error[E0382]: use of moved value: `sender`
   --> src/main.rs
    |
    |         sender.send("hello world!");
    |         ------------------- `sender` moved due to this method call
    |         |
    |         sender.send("second message");
    |         ^^^^^^ value used here after move
    |

note: this function takes ownership of the receiver `self`, which moves `sender`
   --> src/lib.rs
    |
    |     pub fn send(self, message: T) {
    |             ^^^^
    = note: move occurs because `sender` has type `Sender<&str>`,
            which does not implement the `Copy` trait
```

视情况而定, 设计一个能在编译期抓住错误的接口可能极其棘手. 如果情况确实适合这样的接口, 它不仅能给使用者带来更多便利, 还能减少那些现在已由静态保证的事情的运行时检查次数. 例如, 我们不再需要`in_use`标志, 并从`send`方法中去掉了`swap`和检查.

不幸的是, 新的问题可能会出现, 导致更多的运行时开销. 在这个例子中, 问题在于所有权的拆分, 为此我们不得不求助于`Arc`, 并付出一次内存分配的代价.

在安全, 便利, 灵活性, 简单性和性能之间做出权衡是不幸的, 但有时无法避免. Rust总体上力求让你轻松地在所有这些方面都表现出色, 但有时会让你牺牲一点某一方面来最大化另一方面.

## 通过借用避免内存分配(Borrowing to Avoid Allocation)

我们刚刚设计的基于`Arc`的通道实现使用起来非常方便 -- 代价是一些性能, 因为它必须分配内存. 如果我们想为效率做优化, 可以通过让使用者负责共享的`Channel`对象, 用一些便利换取性能. 与其在幕后负责`Channel`的分配和所有权, 我们可以强制使用者创建一个能被`Sender`和`Receiver`借用的`Channel`. 这样, 他们可以选择把这个`Channel`直接放进一个局部变量, 从而避免分配内存的开销.

我们也不得不牺牲一些简单性, 因为现在必须处理借用和生命周期.

所以, 这三个类型现在看起来如下, `Channel`重新变为公开的, 而`Sender`和`Receiver`在某个生命周期内借用它.

```rust
pub struct Channel<T> {
    message: UnsafeCell<MaybeUninit<T>>,
    ready: AtomicBool,
}

unsafe impl<T> Sync for Channel<T> where T: Send {}

pub struct Sender<'a, T> {
    channel: &'a Channel<T>,
}

pub struct Receiver<'a, T> {
    channel: &'a Channel<T>,
}
```

我们不再使用`channel()`函数来创建(`Sender`, `Receiver`)对, 而是回到本章前面用过的`Channel::new`, 让使用者可以把这样的对象创建为一个局部变量.

此外, 我们还需要一种方式, 让使用者创建会借用该`Channel`的`Sender`和`Receiver`对象. 这需要是一次独占借用(`&mut Channel`), 以确保同一个通道不可能有多个发送者或接收者. 通过同时提供`Sender`和`Receiver`, 我们可以把这次独占借用拆分成两个共享借用, 使得发送者和接收者都能引用这个通道, 同时阻止其他任何东西碰这个通道.

这就引出了下面的实现:

```rust
impl<T> Channel<T> {
    pub const fn new() -> Self {
        Self {
            message: UnsafeCell::new(MaybeUninit::uninit()),
            ready: AtomicBool::new(false),
        }
    }

    pub fn split<'a>(&'a mut self) -> (Sender<'a, T>, Receiver<'a, T>) {
        *self = Self::new();
        (Sender { channel: self }, Receiver { channel: self })
    }
}
```

`split`方法, 连同它有些复杂的签名, 值得仔细看一看. 它通过一个独占引用独占地借用`self`, 但把它拆分成两个共享引用, 分别包在`Sender`和`Receiver`类型里. `'a`生命周期表明这两个对象都借用了某个生命周期有限的东西; 在这里就是`Channel`自身. 由于`Channel`被独占借用, 只要`Sender`或`Receiver`对象还存在, 调用者就无法借用或移动它.

然而, 一旦这两个对象都不再存在, 可变借用就到期了, 编译器就会欣然允许第二次调用`split()`来再次借用这个`Channel`对象. 虽然我们可以假定在`Sender`和`Receiver`仍然存在时`split()`不会被再次调用, 但我们无法阻止在这些对象被`drop`或被遗忘之后再调用一次`split()`. 我们需要确保不会意外地为一个`ready`标志已经置位的通道创建新的`Sender`或`Receiver`对象, 因为那会破坏那些防止未定义行为的假设.

通过在`split()`中把`*self`覆盖为一个新的空通道, 我们确保在创建`Sender`和`Receiver`对象时它处于预期的状态. 这还会在旧的`*self`上调用`Drop`实现, 由它负责`drop`之前已发送但未被接收的消息.

> 注意: 由于`split`签名中的生命周期来自`self`, 它可以被省略. 上面代码片段中`split`的签名与下面这个不那么啰嗦的版本完全相同:
>
> ```rust
> pub fn split(&mut self) -> (Sender<T>, Receiver<T>) { … }
> ```
>
> 虽然这个版本没有明确显示返回的对象借用了`self`, 但编译器仍然会完全按照检查那个更啰嗦的版本的方式, 检查生命周期的正确使用.

其余的方法和`Drop`实现与我们的基于`Arc`的实现相同, 只是`Sender`和`Receiver`类型多了一个`'_`生命周期参数. (如果你忘了这些, 编译器会贴心地建议加上它们.) 为了完整起见, 这里是其余的代码:

```rust
impl<T> Sender<'_, T> {
    pub fn send(self, message: T) {
        unsafe { (*self.channel.message.get()).write(message) };
        self.channel.ready.store(true, Release);
    }
}

impl<T> Receiver<'_, T> {
    pub fn is_ready(&self) -> bool {
        self.channel.ready.load(Relaxed)
    }

    pub fn receive(self) -> T {
        if !self.channel.ready.swap(false, Acquire) {
            panic!("no message available!");
        }
        unsafe { (*self.channel.message.get()).assume_init_read() }
    }
}

impl<T> Drop for Channel<T> {
    fn drop(&mut self) {
        if *self.ready.get_mut() {
            unsafe { self.message.get_mut().assume_init_drop() }
        }
    }
}
```

让我们测试一下!

```rust
fn main() {
    let mut channel = Channel::new();
    thread::scope(|s| {
        let (sender, receiver) = channel.split();
        let t = thread::current();
        s.spawn(move || {
            sender.send("hello world!");
            t.unpark();
        });

        while !receiver.is_ready() {
            thread::park();
        }

        assert_eq!(receiver.receive(), "hello world!");
    });
}
```

与基于`Arc`的版本相比, 便利性的下降相当小: 我们只需要多写一行来手动创建一个`Channel`对象. 但请注意, 通道必须在作用域之前创建, 才能向编译器证明它的存在会比发送者和接收者都更久.

要亲眼看看编译器的借用检查器如何工作, 可以试着在不同位置再加上一次`channel.split()`调用. 你会看到, 在线程作用域内第二次调用它会导致错误, 而在作用域之后调用则是可以接受的. 甚至在作用域之前调用`split()`也没问题, 只要你在作用域开始之前就不再使用返回的`Sender`和`Receiver`.

## 阻塞(Blocking)

让我们终于来处理`Channel`最后一个主要的不便之处: 缺少阻塞式接口. 每次测试通道的新变体时, 我们都已经用过线程停放. 把这一模式集成到通道本身应该不会太难.

为了能够解除停放接收者, 发送者需要知道该解除停放哪个线程. `std::thread::Thread`类型表示一个线程的句柄, 正是我们调用`unpark()`所需要的东西. 我们将把接收线程的句柄存储在`Sender`对象里, 如下所示:

```rust
use std::thread::Thread;

pub struct Sender<'a, T> {
    channel: &'a Channel<T>,
    receiving_thread: Thread, // 新增!
}
```

然而, 如果`Receiver`对象在线程之间被发送, 这个句柄就会指向错误的线程. `Sender`对此一无所知, 仍会指向最初持有`Receiver`的那个线程.

我们可以通过让`Receiver`更受限制一些来处理这个问题, 即不再允许它在线程之间发送. 正如第1章的"线程安全: Send与Sync"中所讨论的, 我们可以使用特殊的`PhantomData`标记类型来给我们的结构体加上这个限制. `PhantomData<*const ()>`就能胜任, 因为像`*const ()`这样的裸指针没有实现`Send`:

```rust
pub struct Receiver<'a, T> {
    channel: &'a Channel<T>,
    _no_send: PhantomData<*const ()>, // 新增!
}
```

接下来, 我们必须修改`Channel::split`方法来填入这些新字段, 像这样:

```rust
pub fn split<'a>(&'a mut self) -> (Sender<'a, T>, Receiver<'a, T>) {
    *self = Self::new();
    (
        Sender {
            channel: self,
            receiving_thread: thread::current(), // 新增!
        },
        Receiver {
            channel: self,
            _no_send: PhantomData, // 新增!
        }
    )
}
```

我们为`receiving_thread`字段使用当前线程的句柄, 因为我们返回的`Receiver`对象会留在当前线程上.

`send`方法变化不大, 如下所示. 我们只需要在`receiving_thread`上调用`unpark()`, 以便在接收者正在等待时唤醒它:

```rust
impl<T> Sender<'_, T> {
    pub fn send(self, message: T) {
        unsafe { (*self.channel.message.get()).write(message) };
        self.channel.ready.store(true, Release);
        self.receiving_thread.unpark(); // 新增!
    }
}
```

`receive`函数的变化稍大一些. 新版本在还没有消息时不会panic, 而是会耐心地使用`thread::park()`等待一条消息, 然后重试, 必要时重试任意多次.

```rust
impl<T> Receiver<'_, T> {
    pub fn receive(self) -> T {
        while !self.channel.ready.swap(false, Acquire) {
            thread::park();
        }
        unsafe { (*self.channel.message.get()).assume_init_read() }
    }
}
```

> 注意: 请记住, `thread::park()`可能会虚假地返回. (或者是因为我们的`send`方法之外的某个东西调用了`unpark()`.) 这意味着我们不能假定`park()`返回时`ready`标志已经被置位. 所以, 我们需要用一个循环在被解除停放之后再次检查这个标志.

`Channel<T>`结构体, 它的`Sync`实现, 它的`new`函数以及它的`Drop`实现都保持不变.

让我们试一试!

```rust
fn main() {
    let mut channel = Channel::new();
    thread::scope(|s| {
        let (sender, receiver) = channel.split();
        s.spawn(move || {
            sender.send("hello world!");
        });
        assert_eq!(receiver.receive(), "hello world!");
    });
}
```

显然, 这个`Channel`比上一个用起来更方便, 至少在这个简单的测试程序里是这样. 我们为这份便利付出的代价是牺牲了一些灵活性: 只有调用`split()`的那个线程才能调用`receive()`. 如果你把`send`和`receive`两行对调, 这个程序就不再能编译了. 视使用场景而定, 这可能是完全可以接受的, 也可能是有用的, 还可能非常不方便.

有很多方法可以解决这个问题, 其中许多会给我们带来一些额外的复杂性并影响性能. 总的来说, 我们可以继续探索的变体和权衡几乎是无穷无尽的.

我们很容易就能在这上面耗掉多得离谱的小时数, 为每一种能想象到的使用场景乃至更多场景, 实现另外二十个一次性通道的变体, 每个都有略微不同的特性. 虽然那听起来可能很有趣, 但我们大概应该避开这个兔子洞, 在事情失控之前结束这一章.

## 小结(Summary)

- 通道用于在线程之间发送消息.
- 一个简单而灵活, 但可能效率不高的通道, 只需一个`Mutex`和一个`Condvar`就相对容易实现.
- 一次性通道是设计为只发送一条消息的通道.
- `MaybeUninit<T>`类型可用于表示一个可能尚未初始化的`T`. 它的接口大多是不安全的, 这使得它的使用者有责任跟踪它是否已经初始化, 不复制`Copy`数据, 并在必要时`drop`其内容.
- 不`drop`对象(也称为泄漏或遗忘)是安全的, 但如果没有正当理由, 这样做是不被提倡的.
- panic是创建安全接口的重要工具.
- 按值接收一个非`Copy`对象可用于防止某件事被做不止一次.
- 独占借用以及拆分借用可以成为强制正确性的强大工具.
- 我们可以通过确保一个对象的类型没有实现`Send`来确保它留在同一个线程上, 这可以借助`PhantomData`标记类型来实现.
- 每一个设计和实现决策都涉及权衡, 最好针对具体的使用场景来做出.
- 在没有使用场景的情况下进行设计可能既有趣又有教育意义, 但可能变成一项无止境的任务.
