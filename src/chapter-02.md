# 第2章 原子操作

原子(atomic)一词来自希腊语 ἄτομος, 意为不可分割, 即无法被切成更小碎片的东西. 在计算机科学中, 它被用来描述一种不可分割的操作: 它要么已经完整完成, 要么还没有发生.
正如第1章"借用与数据竞争"一节所述, 多个线程同时读取并修改同一个变量通常会导致未定义行为(undefined behavior). 然而, 原子操作确实允许不同线程安全地读取并修改同一个变量. 由于这样的操作是不可分割的, 它要么完全发生在另一个操作之前, 要么完全发生在另一个操作之后, 从而避免了未定义行为. 稍后, 在第7章中, 我们会看到这在硬件层面是如何工作的.
原子操作是任何涉及多线程的代码的主要构建模块. 所有其他并发原语(concurrency primitive), 例如互斥锁和条件变量, 都是用原子操作实现的.
在Rust中, 原子操作以标准原子类型上的方法的形式提供, 这些类型位于`std::sync::atomic`中. 它们的名字都以`Atomic`开头, 例如`AtomicI32`或`AtomicUsize`. 具体哪些可用取决于硬件架构, 有时还取决于操作系统, 但几乎所有平台都至少提供所有不超过指针大小的原子类型.
与大多数类型不同, 它们允许通过共享引用(例如`&AtomicU8`)进行修改. 这得益于内部可变性(interior mutability), 正如第1章"内部可变性"一节所讨论的那样.
每个可用的原子类型都有相同的接口, 包括用于存储和加载的方法, 用于原子取回并修改(fetch-and-modify)操作的方法, 以及一些更高级的比较并交换(compare-and-exchange)方法. 我们会在本章剩下的部分详细讨论它们.

但是, 在我们深入各种原子操作之前, 需要先简要谈一个叫作内存排序(memory ordering)的概念:

每个原子操作都接受一个`std::sync::atomic::Ordering`类型的参数, 它决定了我们在操作的相对顺序上能得到哪些保证. 所有变体中最简单, 保证也最少的是`Relaxed`. `Relaxed`仍然保证单个原子变量上的一致性, 但对不同变量之间的操作相对顺序不做任何承诺.
这意味着两个线程可能看到对不同变量的操作以不同的顺序发生. 例如, 如果一个线程先写入一个变量, 紧接着又非常快地写入第二个变量, 另一个线程可能看到相反的顺序.
在本章中, 我们只看那些这不成问题的用例, 并且简单地处处使用`Relaxed`, 不再深入细节. 我们会在第3章讨论内存排序的所有细节以及其他可用的内存排序.

## 原子加载与存储操作(Atomic Load and Store Operations)

我们要看的头两个原子操作是最基本的两个: `load`和`store`. 它们的函数签名如下, 以`AtomicI32`为例:

```rust
impl AtomicI32 {
    pub fn load(&self, ordering: Ordering) -> i32;
    pub fn store(&self, value: i32, ordering: Ordering);
}
```

`load`方法原子地加载原子变量中存储的值, `store`方法原子地向其中存储一个新值. 注意`store`方法接受的是共享引用(`&T`)而不是独占引用(`&mut T`), 尽管它会修改值.
让我们看看这两个方法的一些实际用例.

### 示例: 停止标志(Example: Stop Flag)

第一个例子用`AtomicBool`来实现停止标志(stop flag). 这样的标志用来通知其他线程停止运行.

```rust
use std::sync::atomic::AtomicBool;
use std::sync::atomic::Ordering::Relaxed;

fn main() {
    static STOP: AtomicBool = AtomicBool::new(false);

    // 创建一个线程来完成工作.
    let background_thread = thread::spawn(|| {
        while !STOP.load(Relaxed) {
            some_work();
        }
    });

    // 用主线程来监听用户输入.
    for line in std::io::stdin().lines() {
        match line.unwrap().as_str() {
            "help" => println!("commands: help, stop"),
            "stop" => break,
            cmd => println!("unknown command: {cmd:?}"),
        }
    }

    // 通知后台线程它需要停止.
    STOP.store(true, Relaxed);

    // 等待后台线程结束.
    background_thread.join().unwrap();
}
```

在这个例子中, 后台线程反复执行`some_work()`, 而主线程允许用户输入一些命令来与程序交互. 在这个简单的例子中, 唯一有用的命令是`stop`, 它让程序停止.
为了让后台线程停下来, 用原子的`STOP`布尔值把这个条件传达给后台线程. 当前台线程读到`stop`命令时, 它把标志设为`true`, 后台线程在每次新的迭代之前都会检查这个标志. 主线程使用`join`方法等待后台线程完成当前迭代.
只要后台线程定期检查这个标志, 这个简单的方案就工作得很好. 如果它长时间卡在`some_work()`里, 那么从发出停止命令到程序退出之间可能会出现无法接受的延迟.

### 示例: 进度报告(Example: Progress Reporting)

在下一个例子中, 我们在一个后台线程上逐个处理100个条目, 而主线程定期向用户报告进度:

```rust
use std::sync::atomic::AtomicUsize;

fn main() {
    let num_done = AtomicUsize::new(0);

    thread::scope(|s| {
        // 一个后台线程来处理全部100个条目.
        s.spawn(|| {
            for i in 0..100 {
                process_item(i); // 假设这要花一些时间.
                num_done.store(i + 1, Relaxed);
            }
        });

        // 主线程每秒显示一次状态更新.
        loop {
            let n = num_done.load(Relaxed);
            if n == 100 { break; }
            println!("Working.. {n}/100 done");
            thread::sleep(Duration::from_secs(1));
        }
    });

    println!("Done!");
}
```

这一次, 我们使用作用域线程(scoped thread), 它会自动为我们处理线程的`join`(见第1章"作用域线程"一节), 还允许我们借用局部变量.
后台线程每处理完一个条目, 就把已处理条目的数量存入一个`AtomicUsize`. 与此同时, 主线程大约每秒把这个数字显示给用户一次, 告知其进度. 一旦主线程看到全部100个条目都处理完毕, 它就退出作用域, 这会隐式地`join`后台线程, 并告知用户一切都已完成.

#### 同步(Synchronization)

当最后一个条目处理完毕后, 主线程最多可能需要整整一秒才知道, 这在最后引入了不必要的延迟. 为了解决这个问题, 我们可以使用线程停放(thread parking), 在主线程可能感兴趣的新信息出现时把它从睡眠中唤醒(见第1章"线程停放"一节).
下面是同一个例子, 只不过现在使用`thread::park_timeout`而不是`thread::sleep`:

```rust
fn main() {
    let num_done = AtomicUsize::new(0);

    let main_thread = thread::current();

    thread::scope(|s| {
        // 一个后台线程来处理全部100个条目.
        s.spawn(|| {
            for i in 0..100 {
                process_item(i); // 假设这要花一些时间.
                num_done.store(i + 1, Relaxed);
                main_thread.unpark(); // 唤醒主线程.
            }
        });

        // 主线程显示状态更新.
        loop {
            let n = num_done.load(Relaxed);
            if n == 100 { break; }
            println!("Working.. {n}/100 done");
            thread::park_timeout(Duration::from_secs(1));
        }
    });

    println!("Done!");
}
```

变化不大. 我们通过`thread::current()`拿到了主线程的句柄, 后台线程现在用它来在每次状态更新之后`unpark`主线程. 主线程现在使用`park_timeout`而不是`sleep`, 这样它就能被提前唤醒.
现在, 任何状态更新都会立即报告给用户, 同时仍然每秒重复上一次的更新, 以表明程序还在运行.

### 示例: 延迟初始化(Example: Lazy Initialization)

在转向更高级的原子操作之前的最后一个例子, 是关于延迟初始化(lazy initialization)的.
想象有一个值`x`, 我们从文件里读取它, 从操作系统获取它, 或者用其他方式计算它, 并且我们期望它在程序的一次运行期间保持不变. 也许`x`是操作系统的版本, 或者内存总量, 或者tau的第400位数字. 对这个例子来说这并不重要.
由于我们不期望它改变, 我们可以只在第一次需要它时请求或计算它, 并记住结果. 第一个需要它的线程必须计算这个值, 但它可以把它存进一个原子的`static`中, 使所有线程都能用到, 包括它自己以后再次需要时.
让我们看一个这样的例子. 为了保持简单, 我们假设`x`永远不为零, 这样我们就能在它被计算出来之前用零作为占位符.

```rust
use std::sync::atomic::AtomicU64;

fn get_x() -> u64 {
    static X: AtomicU64 = AtomicU64::new(0);
    let mut x = X.load(Relaxed);
    if x == 0 {
        x = calculate_x();
        X.store(x, Relaxed);
    }
    x
}
```

第一个调用`get_x()`的线程会检查`X`这个`static`, 发现它仍然是零, 于是计算它的值, 并把结果存回这个`static`, 以便将来使用. 之后, 任何对`get_x()`的调用都会看到`static`中的值非零, 并立即返回它, 不再重新计算.
然而, 如果第二个线程在第一个线程还在计算`x`时调用`get_x()`, 第二个线程也会看到零, 也会并行地计算`x`. 其中一个线程最终会覆盖另一个的结果, 取决于哪一个先完成. 这叫作竞态(race). 它不是数据竞争(data race), 后者是未定义行为, 在不使用`unsafe`的Rust中不可能发生, 但它仍然是一场胜负不可预测的竞态.
由于我们期望`x`是常量, 谁赢得这场竞态都无所谓, 因为无论谁赢结果都一样. 取决于我们预计`calculate_x()`要花多少时间, 这可能是一个非常高明或者非常糟糕的策略.
如果预计`calculate_x()`要花很长时间, 那么在第一个线程还在初始化`X`时让其他线程等待会更好, 以避免不必要地浪费处理器时间. 你可以用条件变量或线程停放来实现这一点(见第1章"等待: 线程停放与条件变量"一节), 但对于一个小例子来说那很快就变得过于复杂了. Rust标准库恰好通过`std::sync::Once`和`std::sync::OnceLock`提供了这个功能, 所以通常没有必要自己实现.

## 取回并修改操作(Fetch-and-Modify Operations)

现在我们已经看到了基本加载和存储操作的一些用例, 接下来转向更有意思的操作: 取回并修改操作. 这些操作会修改原子变量, 但同时作为单个原子操作加载(取回)原来的值.
最常用的是`fetch_add`和`fetch_sub`, 它们分别执行加法和减法. 其他可用的操作还有用于位运算的`fetch_or`和`fetch_and`, 以及可以用来维护当前最大值或最小值的`fetch_max`和`fetch_min`.
它们的函数签名如下, 以`AtomicI32`为例:

```rust
impl AtomicI32 {
    pub fn fetch_add(&self, v: i32, ordering: Ordering) -> i32;
    pub fn fetch_sub(&self, v: i32, ordering: Ordering) -> i32;
    pub fn fetch_or(&self, v: i32, ordering: Ordering) -> i32;
    pub fn fetch_and(&self, v: i32, ordering: Ordering) -> i32;
    pub fn fetch_nand(&self, v: i32, ordering: Ordering) -> i32;
    pub fn fetch_xor(&self, v: i32, ordering: Ordering) -> i32;
    pub fn fetch_max(&self, v: i32, ordering: Ordering) -> i32;
    pub fn fetch_min(&self, v: i32, ordering: Ordering) -> i32;
    pub fn swap(&self, v: i32, ordering: Ordering) -> i32; // "fetch_store"
}
```

唯一的例外是那个只存储新值, 而不管旧值的操作. 它没有被叫作`fetch_store`, 而是被叫作`swap`.
下面是一个简短的演示, 展示`fetch_add`如何返回操作之前的值:

```rust
use std::sync::atomic::AtomicI32;

let a = AtomicI32::new(100);
let b = a.fetch_add(23, Relaxed);
let c = a.load(Relaxed);

assert_eq!(b, 100);
assert_eq!(c, 123);
```

`fetch_add`操作把`a`从100增加到123, 但返回给我们的是旧值100. 之后的任何操作都会看到值123.
这些操作的返回值并不总是有用. 如果你只需要把操作施加到原子值上, 而对值本身不感兴趣, 那么直接忽略返回值完全可以.
需要牢记的一件重要事情是, `fetch_add`和`fetch_sub`在溢出时实现的是回绕(wrapping)行为. 把值增加到超过可表示的最大值会发生回绕, 得到可表示的最小值. 这与普通整数上的加法和减法运算符的行为不同, 后者在调试模式下遇到溢出会panic.
在本章后面的"比较并交换操作"一节中, 我们会看到如何做带溢出检查的原子加法.
但首先, 让我们看看这些方法的一些真实用例.

### 示例: 多线程进度报告(Example: Progress Reporting from Multiple Threads)

在"示例: 进度报告"中, 我们用`AtomicUsize`报告一个后台线程的进度. 如果我们把工作拆分到例如四个线程上, 每个线程处理25个条目, 我们就需要知道全部四个线程的进度.
我们可以为每个线程使用一个单独的`AtomicUsize`, 在主线程中加载它们并求和, 但更简单的方案是用单个`AtomicUsize`跟踪所有线程已处理条目的总数.
要做到这一点, 我们就不能再使用`store`方法了, 因为那会覆盖其他线程的进度. 取而代之, 我们可以在每处理完一个条目后使用原子加操作来递增计数器.
让我们更新"示例: 进度报告"中的例子, 把工作拆分到四个线程上:

```rust
fn main() {
    let num_done = &AtomicUsize::new(0);

    thread::scope(|s| {
        // 四个后台线程来处理全部100个条目, 每个25个.
        for t in 0..4 {
            s.spawn(move || {
                for i in 0..25 {
                    process_item(t * 25 + i); // 假设这要花一些时间.
                    num_done.fetch_add(1, Relaxed);
                }
            });
        }

        // 主线程每秒显示一次状态更新.
        loop {
            let n = num_done.load(Relaxed);
            if n == 100 { break; }
            println!("Working.. {n}/100 done");
            thread::sleep(Duration::from_secs(1));
        }
    });

    println!("Done!");
}
```

有几处变化. 最重要的是, 我们现在创建四个后台线程而不是一个, 并使用`fetch_add`而不是`store`来修改`num_done`这个原子变量.
更微妙的是, 我们现在为后台线程使用`move`闭包, 而`num_done`现在是一个引用. 这与我们使用`fetch_add`无关, 而是与我们在循环中创建四个线程的方式有关. 这个闭包捕获`t`以知道自己属于四个线程中的哪一个, 从而知道应该从条目0, 25, 50还是75开始. 如果没有`move`关键字, 闭包会尝试以引用方式捕获`t`. 这是不允许的, 因为`t`只在循环期间短暂存在.
作为`move`闭包, 它移动(或复制)自己捕获的变量而不是借用它们, 从而得到`t`的一份副本. 由于它也捕获`num_done`, 我们把那个变量改成了引用, 因为我们仍然想借用同一个`AtomicUsize`. 注意原子类型没有实现`Copy`trait, 所以如果我们试图把一个原子类型移动进不止一个线程, 就会得到错误.
除了闭包捕获的这些微妙之处, 这里改用`fetch_add`非常简单. 我们不知道线程会以什么顺序递增`num_done`, 但由于加法是原子的, 我们什么都不用担心, 并且可以确定当所有线程都完成时它恰好是100.

### 示例: 统计(Example: Statistics)

延续通过原子操作报告其他线程在做什么的思路, 让我们扩展这个例子, 再收集并报告一些关于处理一个条目所花时间的统计信息.
除了`num_done`, 我们再添加两个原子变量`total_time`和`max_time`, 用来跟踪处理条目所花的时间. 我们会用它们报告平均处理时间和峰值处理时间.

```rust
fn main() {
    let num_done = &AtomicUsize::new(0);
    let total_time = &AtomicU64::new(0);
    let max_time = &AtomicU64::new(0);

    thread::scope(|s| {
        // 四个后台线程来处理全部100个条目, 每个25个.
        for t in 0..4 {
            s.spawn(move || {
                for i in 0..25 {
                    let start = Instant::now();
                    process_item(t * 25 + i); // 假设这要花一些时间.
                    let time_taken = start.elapsed().as_micros() as u64;
                    num_done.fetch_add(1, Relaxed);
                    total_time.fetch_add(time_taken, Relaxed);
                    max_time.fetch_max(time_taken, Relaxed);
                }
            });
        }

        // 主线程每秒显示一次状态更新.
        loop {
            let total_time = Duration::from_micros(total_time.load(Relaxed));
            let max_time = Duration::from_micros(max_time.load(Relaxed));
            let n = num_done.load(Relaxed);
            if n == 100 { break; }
            if n == 0 {
                println!("Working.. nothing done yet.");
            } else {
                println!(
                    "Working.. {n}/100 done, {:?} average, {:?} peak",
                    total_time / n as u32,
                    max_time,
                );
            }
            thread::sleep(Duration::from_secs(1));
        }
    });

    println!("Done!");
}
```

后台线程现在使用`Instant::now()`和`Instant::elapsed()`来测量它们在`process_item()`中花的时间. 原子加操作用来把微秒数加到`total_time`上, 原子取最大值操作则用来在`max_time`中跟踪最高的测量值.
主线程把总时间除以已处理条目的数量, 得到平均处理时间, 然后把它与来自`max_time`的峰值时间一起报告.
由于这三个原子变量是分别更新的, 主线程有可能在线程已经递增`num_done`之后, 但还没更新`total_time`之前加载这些值, 从而导致平均值被低估. 更微妙的是, 由于`Relaxed`内存排序对从另一个线程看到的操作相对顺序不做任何保证, 它甚至可能短暂地看到一个更新过的`total_time`值, 同时却仍看到旧的`num_done`值, 从而导致平均值被高估.
在我们的例子里这两者都不是大问题. 最坏的情况只是短暂地向用户报告了一个不准确的平均值.
如果我们想避免这种情况, 可以把这三个统计量放进一个`Mutex`里. 那样我们会在更新这三个数字时短暂地锁定互斥锁, 而这三个数字本身就不再需要是原子的了. 这实际上把三次更新变成了单个原子操作, 代价是加锁和解锁一个互斥锁, 并可能暂时阻塞线程.

### 示例: ID分配(Example: ID Allocation)

让我们转向一个确实需要`fetch_add`返回值的用例. 假设我们需要某个函数`allocate_new_id()`, 它每次被调用时都给出一个新的唯一编号. 我们可能用这些编号来标识程序中的任务或其他东西; 这类东西需要由某种小巧, 易于存储并能在线程之间传递的值来唯一标识, 例如一个整数.
用`fetch_add`实现这个函数其实非常简单:

```rust
use std::sync::atomic::AtomicU32;

fn allocate_new_id() -> u32 {
    static NEXT_ID: AtomicU32 = AtomicU32::new(0);
    NEXT_ID.fetch_add(1, Relaxed)
}
```

我们只需跟踪下一个要发出的编号, 并在每次加载它时递增它. 第一个调用者会得到0, 第二个得到1, 依此类推.
这里唯一的问题是溢出时的回绕行为. 第4,294,967,296次调用会使这个32位整数溢出, 于是下一次调用又会返回0. 这是不是问题取决于用例: 它被调用得这么频繁的可能性有多大, 以及如果这些编号不唯一, 最坏会发生什么? 虽然这看起来是个巨大的数字, 但现代计算机可以在几秒内轻松执行我们的函数这么多次. 如果内存安全依赖于这些编号的唯一性, 那么我们上面的实现就是不可接受的.
为了解决这个问题, 我们可以尝试让函数在调用次数过多时panic, 像这样:

```rust
// 这个版本有问题.
fn allocate_new_id() -> u32 {
    static NEXT_ID: AtomicU32 = AtomicU32::new(0);
    let id = NEXT_ID.fetch_add(1, Relaxed);
    assert!(id < 1000, "too many IDs!");
    id
}
```

现在, `assert`语句在调用一千次之后会panic. 然而, 这发生在原子加操作已经发生之后, 意味着我们panic时`NEXT_ID`已经被递增到1001了. 如果另一个线程随后调用这个函数, 它会在panic之前把它递增到1002, 依此类推. 虽然可能需要长得多的时间, 但我们在4,294,966,296次panic之后还是会遇到同样的问题, 那时`NEXT_ID`又会回绕到零.
这个问题有三种常见的解决方案. 第一种不是在溢出时panic, 而是直接中止(abort)整个进程. `std::process::abort`函数会中止整个进程, 从而排除任何东西继续调用我们函数的可能性. 虽然中止进程可能需要一小段时间, 在这段时间里函数仍可能被其他线程调用, 但在程序真正被中止之前这发生几十亿次的概率可以忽略不计.
事实上, 标准库中`Arc::clone()`的溢出检查就是这样实现的, 以防你以某种方式设法把它克隆`isize::MAX`次. 在64位计算机上那要花几百年, 但如果`isize`只有32位, 那几秒钟就能做到.
处理溢出的第二种方法是在panic之前用`fetch_sub`把计数器再减回去, 像这样:

```rust
fn allocate_new_id() -> u32 {
    static NEXT_ID: AtomicU32 = AtomicU32::new(0);
    let id = NEXT_ID.fetch_add(1, Relaxed);
    if id >= 1000 {
        NEXT_ID.fetch_sub(1, Relaxed);
        panic!("too many IDs!");
    }
    id
}
```

当多个线程同时执行这个函数时, 计数器仍然可能非常短暂地被递增到超过1000, 但它受活跃线程数量的限制. 可以合理地假设永远不会同时有几十亿个活跃线程, 尤其是它们不会都在`fetch_add`和`fetch_sub`之间的短暂瞬间里同时执行同一个函数.
标准库的`thread::scope`实现中, 对运行中线程数量的溢出就是这样处理的.
处理溢出的第三种方法可以说才是唯一真正正确的方法, 因为如果会发生溢出, 它就完全阻止加法发生. 然而, 用我们目前见过的原子操作无法实现这一点. 为此我们需要比较并交换操作, 接下来我们就会探索它.

## 比较并交换操作(Compare-and-Exchange Operations)

最高级, 最灵活的原子操作是比较并交换操作. 这个操作检查原子值是否等于给定的值, 只有在这种情况下才把它替换成一个新值, 而这一切都是作为单个操作原子地完成的. 它会返回之前的值, 并告诉我们它是否执行了替换.
它的签名比我们目前见过的那些要复杂一些. 以`AtomicI32`为例, 它看起来像这样:

```rust
impl AtomicI32 {
    pub fn compare_exchange(
        &self,
        expected: i32,
        new: i32,
        success_order: Ordering,
        failure_order: Ordering
    ) -> Result<i32, i32>;
}
```

暂时忽略内存排序, 它基本上等同于下面的实现, 只不过这一切都是作为单个不可分割的原子操作发生的:

```rust
impl AtomicI32 {
    pub fn compare_exchange(&self, expected: i32, new: i32) -> Result<i32, i32> {
        // 实际上, 加载, 比较和存储
        // 都作为单个原子操作发生.
        let v = self.load();
        if v == expected {
            // 值与期望相符.
            // 替换它并报告成功.
            self.store(new);
            Ok(v)
        } else {
            // 值与期望不符.
            // 保持它不变并报告失败.
            Err(v)
        }
    }
}
```

利用它, 我们可以从原子变量中加载一个值, 执行任何我们喜欢的计算, 然后只在原子变量在此期间没有发生变化时才存储新计算出的值. 如果我们把它放进一个循环, 以便在它确实发生变化时重试, 我们就能用它实现所有其他原子操作, 这使得它成为最通用的一个.
为了演示, 让我们不使用`fetch_add`而把一个`AtomicU32`加一, 只是为了看看`compare_exchange`在实践中是如何使用的:

```rust
fn increment(a: &AtomicU32) {
    let mut current = a.load(Relaxed);
    loop {
        let new = current + 1;
        match a.compare_exchange(current, new, Relaxed, Relaxed) {
            Ok(_) => return,
            Err(v) => current = v,
        }
    }
}
```

1. 首先, 我们加载`a`的当前值.
2. 我们计算想要存入`a`的新值, 不考虑其他线程对`a`可能的并发修改.
3. 我们用`compare_exchange`更新`a`的值, 但*仅当*它的值仍然是我们之前加载的那个值.
4. 如果`a`确实和之前一样, 它现在就被我们的新值替换了, 我们也就完成了.
5. 如果`a`和之前不一样, 那一定是另一个线程在加载之后的短暂瞬间里改变了它. `compare_exchange`操作会把`a`已经变成的那个值交给我们, 我们就改用那个值重试. 加载和更新之间的短暂瞬间非常短, 所以这个循环不太可能迭代超过几次.

> 注意: 如果原子变量在`load`操作之后, 但在`compare_exchange`操作之前从某个值A变成B, 然后又变回A, 它仍然会成功, 即使原子变量在此期间被改变过(并且又改了回来). 在许多情况下, 就像我们的`increment`例子一样, 这不是问题. 然而, 某些算法(通常涉及原子指针)会因此出问题. 这被称为ABA问题(ABA problem).

除了`compare_exchange`, 还有一个类似的方法叫作`compare_exchange_weak`. 区别在于, weak版本即使原子值匹配期望值, 有时也可能不修改值并返回一个`Err`. 在某些平台上, 这个方法可以更高效地实现, 因此当比较并交换虚假(spurious)失败的后果无关紧要时, 应该优先使用它, 例如我们上面的`increment`函数. 在第7章中, 我们会深入底层细节, 弄清weak版本为什么能更高效.

### 示例: 无溢出的ID分配(Example: ID Allocation Without Overflow)

现在, 回到"示例: ID分配"中`allocate_new_id()`的溢出问题.
为了不让`NEXT_ID`递增超过某个上限, 从而防止溢出, 我们可以用`compare_exchange`实现带上限的原子加法. 利用这个想法, 让我们做一个始终能正确处理溢出的`allocate_new_id`版本, 即使在实际不可能发生的情况下也正确:

```rust
fn allocate_new_id() -> u32 {
    static NEXT_ID: AtomicU32 = AtomicU32::new(0);
    let mut id = NEXT_ID.load(Relaxed);
    loop {
        assert!(id < 1000, "too many IDs!");
        match NEXT_ID.compare_exchange_weak(id, id + 1, Relaxed, Relaxed) {
            Ok(_) => return id,
            Err(v) => id = v,
        }
    }
}
```

现在我们会在修改`NEXT_ID`之前检查和panic, 保证它永远不会被递增到超过1000, 从而使溢出不可能发生. 现在如果我们愿意, 可以把上限从1000提高到`u32::MAX`, 而不必担心它可能被递增到超过上限的边界情况.

> 取回并更新(Fetch-Update)
>
> 原子类型有一个便利方法`fetch_update`, 用于比较并交换的循环模式. 它等价于一次加载操作, 后接一个重复执行计算和`compare_exchange_weak`的循环, 就像我们上面所做的那样.
>
> 用它, 我们可以用一行代码实现我们的`allocate_new_id`函数:
>
> ```rust
> NEXT_ID.fetch_update(Relaxed, Relaxed,
>     |n| n.checked_add(1)).expect("too many IDs!")
> ```
>
> 详情请查阅该方法的文档.
>
> 本书不会使用`fetch_update`方法, 这样我们就能专注于各个原子操作.

### 示例: 延迟一次性初始化(Example: Lazy One-Time Initialization)

在"示例: 延迟初始化"中, 我们看过一个对常量值做延迟初始化的例子. 我们做了一个函数, 它在第一次调用时延迟初始化一个值, 但在之后的调用中复用它. 当多个线程在第一次调用时并发运行这个函数, 可能不止一个线程执行初始化, 它们会以不可预测的顺序互相覆盖结果.
对于我们期望是常量的值, 或者当我们不关心值是否变化时, 这没什么问题. 然而, 也有一些用例中这样的值每次初始化得到的都是不同的值, 即使我们需要在程序的单次运行中对这个函数的每次调用都返回同一个值.
例如, 想象一个函数`get_key()`, 它返回一个随机生成的密钥, 而这个密钥在程序的每次运行中只生成一次. 它可能是用于与该程序通信的加密密钥, 需要在程序每次运行时都唯一, 但在一个进程内保持不变.
这意味着我们不能在生成密钥之后简单地使用存储操作, 因为那可能会覆盖另一个线程刚刚生成的密钥, 导致两个线程使用不同的密钥. 相反, 我们可以用`compare_exchange`来确保只在没有其他线程已经存储过密钥时才存储它, 否则就丢弃我们的密钥, 改用已存储的密钥.
下面是这个想法的一个实现:

```rust
fn get_key() -> u64 {
    static KEY: AtomicU64 = AtomicU64::new(0);
    let key = KEY.load(Relaxed);
    if key == 0 {
        let new_key = generate_random_key();
        match KEY.compare_exchange(0, new_key, Relaxed, Relaxed) {
            Ok(_) => new_key,
            Err(k) => k,
        }
    } else {
        key
    }
}
```

1. 我们只在`KEY`尚未初始化时才生成一个新密钥.
2. 我们把`KEY`替换成我们新生成的密钥, 但*仅当*它仍然是零时.
3. 如果我们成功把零换成了我们的新密钥, 就返回新生成的密钥. 之后对`get_key()`的新调用会返回现在存储在`KEY`中的同一个新密钥.
4. 如果我们输掉了这场竞态, 另一个线程比我们先初始化了`KEY`, 我们就忘掉自己新生成的密钥, 改用`KEY`中的密钥.

这是说明`compare_exchange`比它的weak版本更合适的一个好例子. 我们不会在循环中运行比较并交换操作, 而且我们不希望在操作虚假失败时返回零.
正如"示例: 延迟初始化"中提到的, 如果`generate_random_key()`耗时很长, 那么在初始化期间阻塞线程可能更合理, 以避免可能把时间花在生成最终不会被使用的密钥上. Rust标准库通过`std::sync::Once`和`std::sync::OnceLock`提供了这样的功能.

## 小结(Summary)

- 原子操作是不可分割的; 它们要么已经完整完成, 要么还没有发生.
- Rust中的原子操作通过`std::sync::atomic`中的原子类型完成, 例如`AtomicI32`.
- 并非所有原子类型在所有平台上都可用.
- 当涉及多个变量时, 原子操作的相对顺序很棘手. 更多内容见第3章.
- 简单的加载和存储很适合非常基本的线程间通信, 例如停止标志和状态报告.
- 延迟初始化可以以竞态的方式进行, 而不会引起数据竞争.
- 取回并修改操作提供了一小组基本的原子修改, 当多个线程修改同一个原子变量时特别有用.
- 原子加法和减法在溢出时会静默回绕.
- 比较并交换操作是最灵活, 最通用的, 也是构造任何其他原子操作的构建模块.
- weak的比较并交换操作可以稍微更高效一些.
