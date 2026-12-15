# 第8章 操作系统原语

到目前为止, 我们主要关注的是非阻塞(non-blocking)操作. 如果我们想实现互斥锁或条件变量之类的东西, 也就是能够等待另一个线程解锁或通知它的机制, 我们就需要一种高效地阻塞当前线程的方法. 正如我们在第4章中看到的那样, 我们可以不用操作系统的帮助, 通过自旋(spinning), 也就是一遍又一遍地反复尝试某件事来自己做到这一点, 但这很容易浪费大量的处理器时间. 然而, 如果我们想要高效地阻塞, 就需要操作系统内核(kernel)的帮助.

内核, 或者更具体地说, 内核中的调度器(scheduler)部分, 负责决定哪个进程或线程在何时运行, 运行多久, 以及在哪个处理器核心上运行. 当一个线程正在等待某件事发生时, 内核可以不再给它任何处理器时间, 转而优先考虑那些能更好地利用这一稀缺资源的其他线程.

我们需要一种方式告诉内核我们正在等待某件事, 并请求它让我们的线程睡眠, 直到相关的事情发生.

## 与内核交互(Interfacing with the Kernel)

与内核通信的方式在很大程度上取决于操作系统, 而且往往还取决于操作系统的版本. 通常, 这些工作的细节被隐藏在一个或多个替我们处理这些事情的库后面. 例如, 使用Rust标准库, 我们只要调用`File::open()`就能打开一个文件, 而不需要了解操作系统内核接口的任何细节. 类似地, 使用C标准库libc, 可以调用标准的`fopen()`函数来打开文件. 调用这样的函数最终会导致一次对操作系统内核的调用, 也就是系统调用(system call), 它通常通过一条专门的处理器指令完成. (在某些架构上, 那条指令的字面名称就是`syscall`.)

程序通常被期望--有时甚至被要求--不直接发起任何系统调用, 而是使用操作系统随附的更高层的库. 在Unix系统上, 例如基于Linux的系统, libc承担着提供内核标准接口这一特殊角色.

"可移植操作系统接口"(Portable Operating System Interface)标准, 更常被称为POSIX标准, 其中包含了对Unix系统上libc的额外要求. 例如, 除了C标准中的`fopen()`函数, POSIX还额外要求存在用于打开文件的更底层的`open()`和`openat()`函数, 它们通常直接对应一个系统调用. 由于libc在Unix系统上的特殊地位, 用C以外的语言编写的程序通常仍然使用libc来完成它们与内核的所有交互.

Rust软件, 包括标准库, 经常通过同名的libc crate来使用libc.

具体到Linux, 系统调用接口被保证是稳定的, 这让我们可以绕过libc直接发起系统调用. 虽然这不是最常见或最被推荐的做法, 但它正在慢慢变得更流行.

然而, 在macOS上--它也是一个遵循POSIX标准的Unix操作系统--内核的系统调用接口并不稳定, 我们不应该直接使用它. 程序被允许使用的唯一稳定接口, 是由系统随附的库提供的, 例如libc, libc++, 以及面向C, C++, Objective-C和Swift(Apple首选的编程语言)的各种其他库.

Windows不遵循POSIX标准. 它不随附一个作为内核主要接口的扩展libc, 而是随附一组独立的库, 例如`kernel32.dll`, 它们提供Windows特有的函数, 例如用于打开文件的`CreateFileW`. 就像在macOS上一样, 我们不应该使用未文档化的更底层函数, 也不应该直接发起系统调用.

通过它们的库, 操作系统为我们提供了需要与内核交互的同步原语(synchronization primitive), 例如互斥锁和条件变量. 这些原语的实现中哪一部分属于这样的库, 哪一部分属于内核, 在不同操作系统之间差别很大. 例如, 有时互斥锁的加锁和解锁操作直接对应一个内核系统调用, 而在其他系统上, 库会处理大部分操作, 只在某个线程需要被阻塞或唤醒时才执行系统调用. (后者往往更高效, 因为执行系统调用可能很慢.)

## POSIX

作为POSIX线程扩展(POSIX Threads extensions, 更常被称为pthreads)的一部分, POSIX规定了用于并发的数据类型和函数. 虽然从技术上讲它们被规定为独立的系统库libpthread的一部分, 但如今这些功能往往直接包含在libc中.

除了创建和汇合线程(分别是`pthread_create`和`pthread_join`)之类的功能之外, pthread还提供了最常见的同步原语: 互斥锁(`pthread_mutex_t`), 读写锁(`pthread_rwlock_t`)和条件变量(`pthread_cond_t`).

### pthread_mutex_t

pthread的互斥锁必须通过调用`pthread_mutex_init()`来初始化, 并通过`pthread_mutex_destroy()`来销毁. 初始化函数接受一个`pthread_mutexattr_t`类型的参数, 可以用它来配置互斥锁的某些属性.

其中一个属性是它在递归加锁时的行为. 递归加锁发生在已经持有某个锁的同一个线程试图再次锁住它的时候. 在默认设置(`PTHREAD_MUTEX_DEFAULT`)下, 这会导致未定义行为, 但也可以配置为导致错误(`PTHREAD_MUTEX_ERRORCHECK`), 导致死锁(`PTHREAD_MUTEX_NORMAL`), 或者让第二次加锁成功(`PTHREAD_MUTEX_RECURSIVE`).

这些互斥锁通过`pthread_mutex_lock()`或`pthread_mutex_trylock()`加锁, 通过`pthread_mutex_unlock()`解锁.

此外, 与Rust标准库的互斥锁不同, 它们还支持带时间限制的加锁, 这是通过`pthread_mutex_timedlock()`实现的.

`pthread_mutex_t`可以不调用`pthread_mutex_init()`, 而是通过给它赋值为`PTHREAD_MUTEX_INITIALIZER`来静态初始化. 然而, 这只适用于使用默认设置的互斥锁.

### pthread_rwlock_t

pthread的读写锁通过`pthread_rwlock_init()`和`pthread_rwlock_destroy()`来初始化和销毁. 与互斥锁类似, 使用默认设置的`pthread_rwlock_t`也可以用`PTHREAD_RWLOCK_INITIALIZER`静态初始化.

与pthread互斥锁相比, 可以通过初始化函数配置的pthread读写锁属性要少得多. 其中最值得注意的是, 试图递归地对它加写锁总是会导致死锁.

然而, 试图递归地获取额外的读锁被保证会成功, 即使有写者在等待也是如此. 这实际上排除了任何优先考虑写者而非读者的高效实现, 这就是为什么大多数pthread实现都优先考虑读者.

它的接口与`pthread_mutex_t`的接口几乎完全相同, 包括对时间限制的支持, 只是每个加锁函数都有两个变体: 一个供读者使用(`pthread_rwlock_rdlock`), 一个供写者使用(`pthread_rwlock_wrlock`). 也许令人意外的是, 只有一个解锁函数(`pthread_rwlock_unlock`), 用于解锁这两种锁中的任何一种.

### pthread_cond_t

pthread条件变量与pthread互斥锁一起使用. 它通过`pthread_cond_init`和`pthread_cond_destroy`来初始化和销毁, 并有几个可以配置的属性. 其中最值得注意的是, 我们可以配置时间限制使用单调时钟(monotonic clock, 类似Rust的`Instant`)还是实时时钟(real-time clock, 类似Rust的`SystemTime`, 有时也被称为"挂钟时间"(wall-clock time)). 使用默认设置的条件变量, 例如用`PTHREAD_COND_INITIALIZER`静态初始化的条件变量, 使用实时时钟.

等待这样的条件变量(可以选择带时间限制)是通过`pthread_cond_timedwait()`完成的. 唤醒一个正在等待的线程是通过调用`pthread_cond_signal()`完成的, 或者, 要一次性唤醒所有正在等待的线程, 则使用`pthread_cond_broadcast()`.

pthread提供的其余同步原语还有屏障(`pthread_barrier_t`), 自旋锁(`pthread_spinlock_t`)和一次性初始化(`pthread_once_t`), 我们不会讨论它们.

### 在Rust中封装(Wrapping in Rust)

看起来我们可以很容易地把这些pthread同步原语暴露给Rust, 只要把它们对应的C类型(通过libc crate)方便地包装在一个Rust struct中即可, 像这样:

```rust
pub struct Mutex {
    m: libc::pthread_mutex_t,
}
```

然而, 这样做有几个问题, 因为这个pthread类型是为C设计的, 而不是为Rust设计的.

首先, Rust有关于可变性和借用的规则, 这些规则通常不允许在共享的情况下对某个东西进行可变操作. 由于`pthread_mutex_lock`之类的函数很可能会修改互斥锁, 我们就需要内部可变性(interior mutability)来确保这是可以接受的. 所以, 我们必须把它包装在一个`UnsafeCell`中:

```rust
pub struct Mutex {
    m: UnsafeCell<libc::pthread_mutex_t>,
}
```

一个严重得多的问题与移动(move)有关.

在Rust中, 我们一直在移动对象. 例如, 从函数中返回一个对象, 把它作为参数传递, 或者简单地把它赋值到一个新的位置. 我们拥有的一切(并且没有被其他任何东西借用的), 我们都可以自由地把它移动到一个新的位置.

然而在C中, 这一点并不普遍成立. 在C中, 一个类型依赖其内存地址保持不变是相当常见的. 例如, 它可能包含一个指向自身的指针, 或者在某个全局数据结构中存储一个指向自身的指针. 在这种情况下, 把它移动到一个新的位置可能会导致未定义行为.

我们讨论过的那些pthread类型并不保证它们可以被移动, 这在Rust中就成了一个相当大的问题. 即使是一个简单的, 符合Rust习惯的`Mutex::new()`函数也是个问题: 它会返回一个互斥锁对象, 而这会把它移动到内存中的一个新位置.

由于用户总是可以移动他们拥有的任何互斥锁对象, 我们要么需要让他们承诺不会那样做, 办法是把接口标记为不安全(unsafe); 要么需要剥夺他们的所有权, 把所有东西都藏在一个包装器后面(`std::pin::Pin`可以用于此). 这两种都不是好方案, 因为它们会影响我们互斥锁类型的接口, 使它非常容易出错并且/或者用起来很不方便.

这个问题的一个解决方案是把互斥锁包装在一个`Box`中. 通过把pthread互斥锁放在它自己的内存分配中, 即使它的所有者被移动了, 它也会留在内存中的同一个位置.

```rust
pub struct Mutex {
    m: Box<UnsafeCell<libc::pthread_mutex_t>>,
}
```

在Rust 1.62之前, `std::sync::Mutex`在所有Unix平台上就是这样实现的.

这种方法的缺点在于开销: 现在每个互斥锁都会有自己的内存分配, 这给互斥锁的创建, 销毁和使用增加了可观的开销. 另一个缺点是它使得`new`函数无法成为`const`, 这妨碍了拥有静态互斥锁.

即使`pthread_mutex_t`可以被移动, 一个`const fn new`也只能用默认设置来初始化它, 而默认设置在递归加锁时会导致未定义行为. 没有办法设计出一个能阻止递归加锁的安全接口, 所以这意味着我们必须把`lock`函数标记为unsafe, 让用户承诺他们不会那样做.

我们的`Box`方案还遗留了一个问题, 它出现在释放一个已被锁定的互斥锁时. 看起来, 在设计得当的情况下, 应该不可能在`Mutex`处于锁定状态时释放它, 因为当它还被`MutexGuard`借用时是不可能释放它的. `MutexGuard`必须先被释放, 从而解锁`Mutex`.

然而在Rust中, 忘记(或泄漏)一个对象而不释放它是安全的. 这意味着可以写出像这样的代码:

```rust
fn main() {
    let m = Mutex::new(..);
    let guard = m.lock(); // 锁住它 ..
    std::mem::forget(guard); // .. 但不解锁.
}
```

在上面的例子中, `m`会在作用域结束时被释放, 而此时它仍然处于锁定状态. 按照Rust编译器的说法, 这没问题, 因为guard已经被泄漏, 再也无法使用了.

然而, pthread规定, 对一个已被锁定的互斥锁调用`pthread_mutex_destroy()`并不保证能正常工作, 而且可能导致未定义行为. 一种变通办法是在释放我们的`Mutex`时先尝试锁住(再解锁)这个pthread互斥锁, 如果它已经被锁定, 就panic(或者泄漏那个`Box`), 但这会增加更多的开销.

这些问题不仅仅适用于`pthread_mutex_t`, 也适用于我们讨论过的其他类型. 总的来说, pthread同步原语的设计对C来说没问题, 只是不太适合Rust.

