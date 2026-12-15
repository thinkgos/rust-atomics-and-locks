# 第6章 构建我们自己的"Arc"

在第1章的"引用计数"一节中, 我们见过`std::sync::Arc<T>`类型, 它通过引用计数(reference counting)实现共享所有权. `Arc::new`函数会像`Box::new`一样创建一份新的分配(allocation). 然而与`Box`不同, 克隆出来的`Arc`会共享原来的分配, 而不会创建新的分配. 这份共享的分配只有在`Arc`及其所有克隆都被`drop`之后才会被`drop`.

实现这个类型所涉及的内存排序(memory ordering)考量会相当有趣. 在本章中, 我们会通过实现自己的`Arc<T>`把更多理论付诸实践. 我们会从基础版本开始, 然后扩展它, 使其支持用于环状结构的弱指针(weak pointer), 最后以一个与标准库中的实现几乎相同的优化版本结束本章.

## 基础引用计数(Basic Reference Counting)

我们的第一个版本会用一个`AtomicUsize`来统计共享同一份分配的`Arc`对象的数量. 让我们从一个保存该计数器和`T`对象的结构体开始:

```rust
struct ArcData<T> {
    ref_count: AtomicUsize,
    data: T,
}
```

注意这个结构体不是公开的. 它是我们的`Arc`实现的一个内部细节.

接下来是`Arc<T>`结构体本身, 它实际上只是一个指向(共享的)`ArcData<T>`对象的指针.

我们很容易想把它做成`Box<ArcData<T>>`的包装, 用标准的`Box`来处理`ArcData<T>`的分配. 然而, `Box`代表的是独占所有权, 而不是共享所有权. 我们也不能使用引用, 因为我们并不是在借用别人拥有的数据, 而且它的生命周期("直到这个`Arc`的最后一个克隆被`drop`")无法直接用Rust的生命周期表示. 因此, 我们只能退回到使用指针, 并手动处理分配和所有权的概念. 我们会使用`std::ptr::NonNull<T>`而不是`*mut T`或`*const T`, 它表示一个指向`T`且永不为空的指针. 这样一来, `Option<Arc<T>>`就会和`Arc<T>`大小相同, 用空指针表示`None`.

```rust
use std::ptr::NonNull;

pub struct Arc<T> {
    ptr: NonNull<ArcData<T>>,
}
```

对于引用或`Box`, 编译器会自动理解它应该为哪些`T`把你的结构体实现为`Send`或`Sync`. 然而在使用裸指针或`NonNull`时, 它会保守地假定它永远不是`Send`或`Sync`, 除非我们明确告诉它并非如此.

在线程之间发送`Arc<T>`会导致`T`对象被共享, 这要求`T`是`Sync`. 类似地, 在线程之间发送`Arc<T>`可能导致另一个线程`drop`那个`T`, 实际上就是把它转移到了另一个线程, 这要求`T`是`Send`. 换句话说, 当且仅当`T`既是`Send`又是`Sync`时, `Arc<T>`才应该是`Send`. 对于`Sync`也完全一样, 因为共享的`&Arc<T>`可以被克隆成一个新的`Arc<T>`.

```rust
unsafe impl<T: Send + Sync> Send for Arc<T> {}
unsafe impl<T: Send + Sync> Sync for Arc<T> {}
```

对于`Arc<T>::new`, 我们需要创建一份新的分配, 其中包含一个引用计数为1的`ArcData<T>`. 我们会用`Box::new`创建新的分配, 用`Box::leak`放弃我们对这份分配的独占所有权, 再用`NonNull::from`把它变成指针:

```rust
impl<T> Arc<T> {
    pub fn new(data: T) -> Arc<T> {
        Arc {
            ptr: NonNull::from(Box::leak(Box::new(ArcData {
                ref_count: AtomicUsize::new(1),
                data,
            }))),
        }
    }

    …
}
```

我们知道只要`Arc`对象存在, 这个指针就总是指向一个有效的`ArcData<T>`. 然而, 这并不是编译器知道或替我们检查的事, 所以通过指针访问`ArcData`需要使用`unsafe`代码. 我们会添加一个私有辅助函数, 用于从`Arc`得到`ArcData`, 因为这件事我们需要做很多次:

```rust
fn data(&self) -> &ArcData<T> {
    unsafe { self.ptr.as_ref() }
}
```

有了它, 我们现在就可以实现`Deref`trait, 让我们的`Arc<T>`透明地表现得像指向`T`的引用:

```rust
impl<T> Deref for Arc<T> {
    type Target = T;

    fn deref(&self) -> &T {
        &self.data().data
    }
}
```

注意我们没有实现`DerefMut`. 由于`Arc<T>`代表共享所有权, 我们不能无条件地提供`&mut T`.

接下来是`Clone`的实现. 克隆出来的`Arc`会先增加引用计数器, 然后使用同一个指针:

```rust
impl<T> Clone for Arc<T> {
    fn clone(&self) -> Self {
        // TODO: 处理溢出.
        self.data().ref_count.fetch_add(1, Relaxed);
        Arc {
            ptr: self.ptr,
        }
    }
}
```

我们可以使用`Relaxed`内存排序来增加引用计数器, 因为没有任何针对其他变量的操作需要严格地发生在这个原子操作之前或之后. 在这个操作之前, 我们就已经(通过原来的`Arc`)访问过其中包含的`T`, 而这一点在操作之后依然成立(只不过现在是通过至少两个`Arc`对象).

`Arc`需要被克隆很多次, 计数器才有可能溢出, 但在循环中运行`std::mem::forget(arc.clone())`就能让它发生. 我们可以使用第2章的"示例: ID分配"和"示例: 无溢出的ID分配"中讨论的任何一种技术来处理这个问题.

为了让正常(不溢出)的情况尽可能高效, 我们会保留原来的`fetch_add`, 并在计数器离溢出近得令人不安时直接中止整个进程:

```rust
if self.data().ref_count.fetch_add(1, Relaxed) > usize::MAX / 2 {
    std::process::abort();
}
```

> 注意: 中止进程并不是瞬间完成的, 这中间会留出一段时间, 在此期间另一个线程也可能调用`Arc::clone`, 进一步增加引用计数器. 因此, 只检查`usize::MAX - 1`是不够的. 然而, 用`usize::MAX / 2`作为上限是可行的: 假设每个线程至少占用几个字节的内存, 那么同时存在`usize::MAX / 2`个线程是不可能的.

正如克隆时增加计数器一样, `drop` `Arc`时我们需要减少它. 看到计数器从1变成0的那个线程知道它`drop`了最后一个`Arc<T>`, 并负责`drop`并回收`ArcData<T>`的分配. 我们会用`Box::from_raw`重新获得对这份分配的独占所有权, 然后立刻用`drop()`把它`drop`掉:

```rust
impl<T> Drop for Arc<T> {
    fn drop(&mut self) {
        // TODO: 内存排序.
        if self.data().ref_count.fetch_sub(1, …) == 1 {
            unsafe {
                drop(Box::from_raw(self.ptr.as_ptr()));
            }
        }
    }
}
```

对于这个操作, 我们不能使用`Relaxed`, 也就是放宽排序(relaxed ordering), 因为我们需要确保在`drop`数据时没有别的东西还在访问它. 换句话说, 之前每一个`Arc`克隆的`drop`都必须发生在最后一次`drop`之前. 因此, 最后的`fetch_sub`必须与之前每一次`fetch_sub`操作建立先行发生(happens-before)关系, 我们可以用释放与获取排序(release and acquire ordering)做到这一点: 把计数器从例如2减到1实际上是在"释放"数据, 而把它从1减到0则是在"获取"数据的所有权.

我们可以使用`AcqRel`内存排序来覆盖这两种情况, 但只有最后一次减到0的递减需要`Acquire`, 其他递减只需要`Release`. 为了效率, 我们会对`fetch_sub`操作只使用`Release`, 并且只在必要时使用一个单独的`Acquire`内存屏障(memory fence):

```rust
if self.data().ref_count.fetch_sub(1, Release) == 1 {
    fence(Acquire);
    unsafe {
        drop(Box::from_raw(self.ptr.as_ptr()));
    }
}
```

### 测试(Testing It)

为了测试我们的`Arc`是否按预期工作, 我们可以写一个单元测试, 创建一个包含特殊对象的`Arc`, 这个特殊对象能让我们知道它何时被`drop`:

```rust
#[test]
fn test() {
    static NUM_DROPS: AtomicUsize = AtomicUsize::new(0);

    struct DetectDrop;

    impl Drop for DetectDrop {
        fn drop(&mut self) {
            NUM_DROPS.fetch_add(1, Relaxed);
        }
    }

    // 创建两个`Arc`, 共享一个包含字符串和`DetectDrop`的对象,
    // 用于检测它何时被释放.
    let x = Arc::new(("hello", DetectDrop));
    let y = x.clone();

    // 把`x`发送到另一个线程, 并在那里使用它.
    let t = std::thread::spawn(move || {
        assert_eq!(x.0, "hello");
    });

    // 与此同时, `y`在这里应该仍然可用.
    assert_eq!(y.0, "hello");

    // 等待线程结束.
    t.join().unwrap();

    // 现在已经释放了一个`Arc`, 即`x`.
    // 我们仍然持有`y`, 所以这个对象还不应该被释放.
    assert_eq!(NUM_DROPS.load(Relaxed), 0);

    // 释放剩下的那个`Arc`.
    drop(y);

    // 现在`y`也被释放了,
    // 这个对象应该已经被释放.
    assert_eq!(NUM_DROPS.load(Relaxed), 1);
}
```

这段代码可以正常编译并运行, 所以我们的`Arc`看起来确实按预期工作! 虽然这令人鼓舞, 但它并不能证明这个实现完全正确. 建议使用一个涉及许多线程的长时间压力测试来获得更多信心.

> Miri
>
> 使用Miri来运行测试也可能非常有用. Miri是一个实验性的工具, 但非常有用且强大, 用于检查`unsafe`代码中的各种形式的未定义行为.
>
> Miri是Rust编译器中级中间表示(mid-level intermediate representation)的解释器. 这意味着它运行你的代码的方式不是把它编译成原生处理器指令, 而是在类型和生命周期等信息仍然可用的阶段解释它. 因此, Miri运行程序的速度明显慢于正常编译运行, 但它能够检测出许多会导致未定义行为的错误.
>
> 它包含对检测数据竞争的实验性支持, 这使它能够检测内存排序问题.
>
> 有关更多细节和使用Miri的指南, 请参阅它的GitHub页面.

### 修改(Mutation)

如前所述, 我们不能为我们的`Arc`实现`DerefMut`. 我们无法无条件地承诺对数据的独占访问(`&mut T`), 因为它可能通过其他`Arc`对象被访问.

不过, 我们可以有条件地允许这样做. 我们可以做一个方法, 只在引用计数器为1时才给出`&mut T`, 以此证明没有其他`Arc`对象可以用来访问同一份数据.

这个函数我们称之为`get_mut`, 它必须接收`&mut Self`, 以确保没有别的东西能用同一个`Arc`访问那个`T`. 如果那个唯一的`Arc`仍然可以被共享, 那么知道"只有一个`Arc`"就毫无意义了.

我们需要使用获取排序(acquire ordering)来确保之前持有该`Arc`克隆的线程不再访问数据. 我们需要与导致引用计数器变成1的每一次`drop`建立先行发生关系.

这只在引用计数器确实为1时才重要; 如果它更大, 我们就不会提供`&mut T`, 内存排序也就无关紧要了. 所以我们可以使用一次放宽加载, 后跟一个有条件的获取屏障, 如下所示:

```rust
pub fn get_mut(arc: &mut Self) -> Option<&mut T> {
    if arc.data().ref_count.load(Relaxed) == 1 {
        fence(Acquire);
        // 安全性: 没有别的东西能访问数据, 因为只有一个`Arc`,
        // 而我们对它拥有独占访问权.
        unsafe { Some(&mut arc.ptr.as_mut().data) }
    } else {
        None
    }
}
```

这个函数不接收`self`参数, 而是接收一个普通参数(名为`arc`). 这意味着它只能以`Arc::get_mut(&mut a)`的形式调用, 而不能以`a.get_mut()`的形式调用. 对于实现了`Deref`的类型, 这是值得推荐的做法, 可以避免与底层`T`上同名的方法产生歧义.

返回的可变引用会隐式地从参数借用生命周期, 这意味着只要返回的`&mut T`还在, 就没有任何东西能使用原来的`Arc`, 从而允许安全的修改.

当`&mut T`的生命周期结束时, `Arc`又可以再次被使用, 并与其他线程共享. 你可能会想, 对于之后访问数据的线程, 我们是否需要担心内存排序. 然而, 这件事该由用来把`Arc`(或它的一个新克隆)共享给另一个线程的机制负责. (例如, 一个互斥锁, 一个通道, 或者创建一个新线程.)

## 弱指针(Weak Pointers)

在表示内存中由多个对象构成的结构时, 引用计数会非常有用. 例如, 树结构中的每个节点都可以包含指向其每个子节点的一个`Arc`. 这样, 当一个节点被`drop`时, 它那些不再被使用的子节点也会(递归地)全部被`drop`.

然而, 对于环状结构, 这种做法就失效了. 如果一个子节点也包含指向其父节点的一个`Arc`, 那么两者都不会被`drop`, 因为对其中任何一个来说, 总会有至少一个`Arc`仍然指向它.

标准库的`Arc`为这个问题提供了一个解决方案: `Weak<T>`. `Weak<T>`也称为弱指针, 它的行为有点像`Arc<T>`, 但不会阻止一个对象被`drop`. 一个`T`可以在多个`Arc<T>`和`Weak<T>`对象之间共享, 但当所有`Arc<T>`对象都消失后, `T`就会被`drop`, 不管是否还有`Weak<T>`对象存在.

这意味着`Weak<T>`可以在没有`T`的情况下存在, 因此不能像`Arc<T>`那样无条件地提供`&T`. 不过, 要想在给定`Weak<T>`的情况下访问`T`, 可以通过它的`upgrade()`方法把它升级(upgrade)为一个`Arc<T>`. 该方法返回`Option<Arc<T>>`, 如果`T`已经被`drop`则返回`None`.

在基于`Arc`的结构中, `Weak`可以用来打破环. 例如, 树结构中的子节点可以用`Weak`而不是`Arc`来表示其父节点. 这样, 父节点的`drop`就不会因为其子节点的存在而受阻.

让我们来实现它.

和之前一样, 当`Arc`对象的数量变为零时, 我们就可以`drop`其中包含的`T`对象. 然而, 我们还不能`drop`并回收`ArcData`, 因为可能仍有弱指针指向它. 只有当最后一个`Weak`指针也消失后, 我们才能`drop`并回收`ArcData`.

所以我们会使用两个计数器: 一个用于"引用`T`的东西的数量", 另一个用于"引用`ArcData<T>`的东西的数量". 换句话说, 第一个计数器和之前一样: 它统计`Arc`对象, 而第二个计数器同时统计`Arc`和`Weak`对象.

我们还需要某种机制, 使我们能够在`ArcData<T>`仍被弱指针使用时`drop`其中包含的对象(`T`). 我们会使用`Option<T>`, 这样当数据被`drop`时可以用`None`, 并把它包在`UnsafeCell`中以获得内部可变性(interior mutability)(见第1章的"内部可变性"一节), 使得在`ArcData<T>`并非被独占拥有时也能这样做:

```rust
struct ArcData<T> {
    /// `Arc`的数量.
    data_ref_count: AtomicUsize,
    /// `Arc`和`Weak`的数量之和.
    alloc_ref_count: AtomicUsize,
    /// 数据. 如果只剩下弱指针, 则为`None`.
    data: UnsafeCell<Option<T>>,
}
```

如果我们把一个`Weak<T>`看作负责让`ArcData<T>`保持存活的对象, 那么把`Arc<T>`实现为一个包含`Weak<T>`的结构体就说得通了, 因为`Arc<T>`需要做同样的事, 而且做得更多.

```rust
pub struct Arc<T> {
    weak: Weak<T>,
}

pub struct Weak<T> {
    ptr: NonNull<ArcData<T>>,
}

unsafe impl<T: Sync + Send> Send for Weak<T> {}
unsafe impl<T: Sync + Send> Sync for Weak<T> {}
```

`new`函数和之前基本相同, 只是现在有两个计数器需要同时初始化:

```rust
impl<T> Arc<T> {
    pub fn new(data: T) -> Arc<T> {
        Arc {
            weak: Weak {
                ptr: NonNull::from(Box::leak(Box::new(ArcData {
                    alloc_ref_count: AtomicUsize::new(1),
                    data_ref_count: AtomicUsize::new(1),
                    data: UnsafeCell::new(Some(data)),
                }))),
            },
        }
    }

    …
}
```

和之前一样, 我们假定`ptr`字段总是指向一个有效的`ArcData<T>`. 这一次, 我们会把这个假定编码为`Weak<T>`上的一个私有`data()`辅助方法:

```rust
impl<T> Weak<T> {
    fn data(&self) -> &ArcData<T> {
        unsafe { self.ptr.as_ref() }
    }

    …
}
```

在`Arc<T>`的`Deref`实现中, 我们现在必须使用`UnsafeCell::get()`来获得指向单元格内容的指针, 并使用`unsafe`代码来承诺此时它可以被安全地共享. 我们还需要用`as_ref().unwrap()`来获得指向`Option<T>`内部的引用. 我们不必担心它会panic, 因为只有当没有`Arc`对象剩下时`Option`才会是`None`.

```rust
impl<T> Deref for Arc<T> {
    type Target = T;

    fn deref(&self) -> &T {
        let ptr = self.weak.data().data.get();

        // 安全性: 既然有一个指向数据的`Arc`,
        // 那么数据就存在, 并且可以被共享.
        unsafe { (*ptr).as_ref().unwrap() }
    }
}
```

`Weak<T>`的`Clone`实现相当直接, 它和之前`Arc<T>`的`Clone`实现几乎完全相同:

```rust
impl<T> Clone for Weak<T> {
    fn clone(&self) -> Self {
        if self.data().alloc_ref_count.fetch_add(1, Relaxed) > usize::MAX / 2 {
            std::process::abort();
        }
        Weak { ptr: self.ptr }
    }
}
```

在我们新的`Arc<T>`的`Clone`实现中, 我们需要同时增加两个计数器. 我们会直接用`self.weak.clone()`来复用上面针对第一个计数器的代码, 这样我们就只需要手动增加第二个计数器:

```rust
impl<T> Clone for Arc<T> {
    fn clone(&self) -> Self {
        let weak = self.weak.clone();
        if weak.data().data_ref_count.fetch_add(1, Relaxed) > usize::MAX / 2 {
            std::process::abort();
        }
        Arc { weak }
    }
}
```

`drop`一个`Weak`应该减少它的计数器, 并在计数器从1变成0时`drop`并回收`ArcData`. 这与我们之前`Arc`的`Drop`实现完全相同.

```rust
impl<T> Drop for Weak<T> {
    fn drop(&mut self) {
        if self.data().alloc_ref_count.fetch_sub(1, Release) == 1 {
            fence(Acquire);
            unsafe {
                drop(Box::from_raw(self.ptr.as_ptr()));
            }
        }
    }
}
```

`drop`一个`Arc`应该同时减少两个计数器. 注意其中一个已经自动处理好了, 因为每个`Arc`都包含一个`Weak`, 所以`drop` `Arc`也会导致`drop`一个`Weak`. 我们只需要处理另一个计数器:

```rust
impl<T> Drop for Arc<T> {
    fn drop(&mut self) {
        if self.weak.data().data_ref_count.fetch_sub(1, Release) == 1 {
            fence(Acquire);
            let ptr = self.weak.data().data.get();
            // 安全性: 数据引用计数器为零, 所以没有东西会访问它.
            unsafe {
                (*ptr) = None;
            }
        }
    }
}
```

> 注意: 在Rust中`drop`一个对象会先运行它的`Drop::drop`函数(如果它实现了`Drop`), 然后逐个递归地`drop`它的所有字段.

`get_mut`方法中的检查基本保持不变, 只是现在需要把弱指针也考虑进去. 在检查独占性时忽略弱指针看起来似乎可行, 但`Weak<T>`可以在任何时候被升级为`Arc<T>`. 因此, `get_mut`必须先确认没有其他`Arc<T>`或`Weak<T>`指针, 才能给出`&mut T`:

```rust
impl<T> Arc<T> {
    …

    pub fn get_mut(arc: &mut Self) -> Option<&mut T> {
        if arc.weak.data().alloc_ref_count.load(Relaxed) == 1 {
            fence(Acquire);
            // 安全性: 没有别的东西能访问数据, 因为只有一个`Arc`,
            // 而我们对它拥有独占访问权, 并且没有弱指针.
            let arcdata = unsafe { arc.weak.ptr.as_mut() };
            let option = arcdata.data.get_mut();
            // 我们知道数据仍然可用, 因为我们有一个指向它的`Arc`,
            // 所以这里不会panic.
            let data = option.as_mut().unwrap();
            Some(data)
        } else {
            None
        }
    }

    …
}
```

接下来是升级弱指针. 只有数据仍然存在时, 才能把一个`Weak`升级为`Arc`. 如果只剩下弱指针, 那么就没有数据可以通过`Arc`共享了. 所以我们必须增加`Arc`的计数器, 但只有在它还不是零的时候才能这样做. 我们会使用一个比较并交换(compare-and-exchange)循环(见第2章的"比较并交换操作"一节)来完成这件事.

和之前一样, 增加引用计数器使用放宽排序就可以了. 没有任何针对其他变量的操作需要严格地发生在这个原子操作之前或之后.

```rust
impl<T> Weak<T> {
    …

    pub fn upgrade(&self) -> Option<Arc<T>> {
        let mut n = self.data().data_ref_count.load(Relaxed);
        loop {
            if n == 0 {
                return None;
            }
            assert!(n < usize::MAX);
            if let Err(e) =
                self.data()
                    .data_ref_count
                    .compare_exchange_weak(n, n + 1, Relaxed, Relaxed)
            {
                n = e;
                continue;
            }
            return Some(Arc { weak: self.clone() });
        }
    }
}
```

> 注意: 这一次我们可以检查`n < usize::MAX`, 因为这个断言会在我们修改`data_ref_count`*之前*panic.

反过来, 从`Arc<T>`得到一个`Weak<T>`要简单得多:

```rust
impl<T> Arc<T> {
    …

    pub fn downgrade(arc: &Self) -> Weak<T> {
        arc.weak.clone()
    }
}
```

### 测试(Testing It)

为了快速测试我们的成果, 我们会修改之前的单元测试, 让它使用弱指针, 并验证它们能在预期的时候被升级:

```rust
#[test]
fn test() {
    static NUM_DROPS: AtomicUsize = AtomicUsize::new(0);

    struct DetectDrop;

    impl Drop for DetectDrop {
        fn drop(&mut self) {
            NUM_DROPS.fetch_add(1, Relaxed);
        }
    }

    // 创建一个`Arc`和两个弱指针.
    let x = Arc::new(("hello", DetectDrop));
    let y = Arc::downgrade(&x);
    let z = Arc::downgrade(&x);

    let t = std::thread::spawn(move || {
        // 此时弱指针应该可以被升级.
        let y = y.upgrade().unwrap();
        assert_eq!(y.0, "hello");
    });
    assert_eq!(x.0, "hello");
    t.join().unwrap();

    // 数据还不应该被释放,
    // 并且弱指针应该可以被升级.
    assert_eq!(NUM_DROPS.load(Relaxed), 0);
    assert!(z.upgrade().is_some());

    drop(x);

    // 现在数据应该被释放了,
    // 并且弱指针应该不能再被升级.
    assert_eq!(NUM_DROPS.load(Relaxed), 1);
    assert!(z.upgrade().is_none());
}
```

这段代码同样可以正常编译并运行, 于是我们就有了一个非常可用的手写`Arc`实现.

## 优化(Optimizing)

虽然弱指针很有用, 但`Arc`类型经常在不带任何弱指针的情况下使用. 我们上一个实现的一个缺点是, 克隆和`drop` `Arc`现在各自都需要两次原子操作, 因为它们必须同时增加或减少两个计数器. 这使得所有`Arc`的使用者都要"为弱指针的成本买单", 即使他们根本没有用到弱指针.

解决方案似乎就是把`Arc<T>`和`Weak<T>`指针分开计数, 但那样我们就无法原子地检查两个计数器是否都为零了. 为了理解为什么这是个问题, 设想我们有一个线程正在执行下面这个恼人的函数:

```rust
fn annoying(mut arc: Arc<Something>) {
    loop {
        let weak = Arc::downgrade(&arc);
        drop(arc);
        println!("I have no Arc!");
        arc = weak.upgrade().unwrap();
        drop(weak);
        println!("I have no Weak!");
    }
}
```

这个线程不断地降级和升级一个`Arc`, 以至于它反复循环经过一些时刻: 在这些时刻它不持有任何`Arc`, 并打印出`I have no Arc!`; 而在另一些时刻它不持有任何`Weak`, 并打印出`I have no Weak!`. 如果我们检查两个计数器, 看是否还有线程在使用这份分配, 那么只要运气不好, 这个线程就有可能隐藏自己的存在: 在它打印`I have no Arc!`期间检查`Arc`计数器, 而在它打印`I have no Weak!`期间检查`Weak`计数器.

在上一个实现中, 我们通过把每个`Arc`也计为一个`Weak`来解决这个问题. 一个更巧妙的方法是, 把所有`Arc`指针合计为一个单一的`Weak`指针. 这样一来, 只要还存在至少一个`Arc`对象, 弱指针计数器(`alloc_ref_count`)就永远不会变成零, 这一点和我们上一个实现一样, 但克隆一个`Arc`完全不需要碰那个计数器. 只有`drop`最后一个`Arc`时才会同时减少弱指针计数器.

让我们试试看.

这一次, 我们不能简单地把`Arc<T>`实现为`Weak<T>`的包装, 所以两者都会包装一个指向该分配的非空指针:

```rust
pub struct Arc<T> {
    ptr: NonNull<ArcData<T>>,
}

unsafe impl<T: Sync + Send> Send for Arc<T> {}
unsafe impl<T: Sync + Send> Sync for Arc<T> {}

pub struct Weak<T> {
    ptr: NonNull<ArcData<T>>,
}

unsafe impl<T: Sync + Send> Send for Weak<T> {}
unsafe impl<T: Sync + Send> Sync for Weak<T> {}
```

既然我们正在优化实现, 不妨用`std::mem::ManuallyDrop<T>`代替`Option<T>`, 把`ArcData<T>`稍微变小一点. 我们用`Option<T>`是为了在`drop`数据时能把`Some(T)`替换成`None`, 但实际上我们并不需要一个单独的`None`状态来告诉我们数据已经没了, 因为`Arc<T>`的存在与否已经说明了这一点. `ManuallyDrop<T>`占用的空间和`T`完全相同, 但允许我们通过一次对`ManuallyDrop::drop()`的`unsafe`调用, 在任何时候手动`drop`它:

```rust
use std::mem::ManuallyDrop;

struct ArcData<T> {
    /// `Arc`的数量.
    data_ref_count: AtomicUsize,
    /// `Weak`的数量, 如果存在`Arc`则再加一.
    alloc_ref_count: AtomicUsize,
    /// 数据. 如果只剩下弱指针, 则被释放.
    data: UnsafeCell<ManuallyDrop<T>>,
}
```

`Arc::new`函数几乎保持不变, 像之前一样把两个计数器都初始化为1, 只是现在使用`ManuallyDrop::new()`而不是`Some()`:

```rust
impl<T> Arc<T> {
    pub fn new(data: T) -> Arc<T> {
        Arc {
            ptr: NonNull::from(Box::leak(Box::new(ArcData {
                alloc_ref_count: AtomicUsize::new(1),
                data_ref_count: AtomicUsize::new(1),
                data: UnsafeCell::new(ManuallyDrop::new(data)),
            }))),
        }
    }

    …
}
```

`Deref`实现不能再使用`Weak`类型上的私有`data`方法了, 所以我们会在`Arc<T>`上添加同样的私有辅助函数:

```rust
impl<T> Arc<T> {
    …

    fn data(&self) -> &ArcData<T> {
        unsafe { self.ptr.as_ref() }
    }

    …
}

impl<T> Deref for Arc<T> {
    type Target = T;

    fn deref(&self) -> &T {
        // 安全性: 既然有一个指向数据的`Arc`, 那么数据就存在, 并且可以被共享.
        unsafe { &*self.data().data.get() }
    }
}
```

`Weak<T>`的`Clone`和`Drop`实现与我们上一个实现完全相同. 为完整起见, 这里把它们列出来, 包括私有的`Weak::data`辅助函数:

```rust
impl<T> Weak<T> {
    fn data(&self) -> &ArcData<T> {
        unsafe { self.ptr.as_ref() }
    }

    …
}

impl<T> Clone for Weak<T> {
    fn clone(&self) -> Self {
        if self.data().alloc_ref_count.fetch_add(1, Relaxed) > usize::MAX / 2 {
            std::process::abort();
        }
        Weak { ptr: self.ptr }
    }
}

impl<T> Drop for Weak<T> {
    fn drop(&mut self) {
        if self.data().alloc_ref_count.fetch_sub(1, Release) == 1 {
            fence(Acquire);
            unsafe {
                drop(Box::from_raw(self.ptr.as_ptr()));
            }
        }
    }
}
```

现在我们来到了这个新优化实现的核心之处--克隆一个`Arc<T>`如今只需要碰一个计数器:

```rust
impl<T> Clone for Arc<T> {
    fn clone(&self) -> Self {
        if self.data().data_ref_count.fetch_add(1, Relaxed) > usize::MAX / 2 {
            std::process::abort();
        }
        Arc { ptr: self.ptr }
    }
}
```

类似地, `drop`一个`Arc<T>`现在也只需要减少一个计数器, 唯一的例外是看到该计数器从1变成0的最后一次`drop`. 在这种情况下, 弱指针计数器也需要减少, 这样在没有弱指针剩下时它才能变成零. 我们只需凭空创建一个`Weak<T>`并立刻`drop`它, 就能做到这一点:

```rust
impl<T> Drop for Arc<T> {
    fn drop(&mut self) {
        if self.data().data_ref_count.fetch_sub(1, Release) == 1 {
            fence(Acquire);
            // 安全性: 数据引用计数器为零, 所以没有东西会再访问数据.
            unsafe {
                ManuallyDrop::drop(&mut *self.data().data.get());
            }
            // 现在没有`Arc<T>`剩下了,
            // 释放那个代表所有`Arc<T>`的隐式弱指针.
            drop(Weak { ptr: self.ptr });
        }
    }
}
```

`Weak<T>`上的`upgrade`方法基本保持不变, 只是它不再克隆一个弱指针, 因为它不再需要增加弱指针计数器了. 升级只有在已经至少有一个指向该分配的`Arc<T>`时才能成功, 这意味着`Arc`已经在弱指针计数器中计算在内了.

```rust
impl<T> Weak<T> {
    …

    pub fn upgrade(&self) -> Option<Arc<T>> {
        let mut n = self.data().data_ref_count.load(Relaxed);
        loop {
            if n == 0 {
                return None;
            }
            assert!(n < usize::MAX);
            if let Err(e) =
                self.data()
                    .data_ref_count
                    .compare_exchange_weak(n, n + 1, Relaxed, Relaxed)
            {
                n = e;
                continue;
            }
            return Some(Arc { ptr: self.ptr });
        }
    }
}
```

到目前为止, 这个实现和我们上一个实现之间的差别非常小. 不过, 真正棘手的地方是我们还需要实现的最后两个方法: `downgrade`和`get_mut`.

和之前不同, `get_mut`方法现在需要检查两个计数器是否都等于1, 才能确定是否只剩下一个`Arc<T>`且没有`Weak<T>`了, 因为现在一个值为1的弱指针计数器可能代表多个`Arc<T>`指针. 读取这两个计数器是两次分别发生在(略微)不同时刻的操作, 所以我们必须非常小心, 不要漏掉任何并发的降级操作, 就像我们在"优化"一节开头看到的那种情况.

如果我们先检查`data_ref_count`是不是1, 那么就可能在我们检查另一个计数器之前漏掉一个随后的`upgrade()`. 但是, 如果我们先检查`alloc_ref_count`是不是1, 那么就可能在我们检查另一个计数器之前漏掉一个随后的`downgrade()`.

摆脱这个困境的办法是短暂地通过"锁住"弱指针计数器来阻止`downgrade()`操作. 要做到这一点, 我们不需要互斥锁之类的东西. 我们可以用一个特殊值, 比如`usize::MAX`, 来表示弱指针计数器的特殊"已锁定"状态. 它只会被锁定非常短暂的时间, 仅够加载另一个计数器, 所以在`downgrade`方法恰好和`get_mut`在同一时刻运行的罕见情况下, 它可以一直自旋到解锁为止.

所以, 在`get_mut`中我们首先要检查`alloc_ref_count`是不是1, 如果确实是1, 就同时把它替换成`usize::MAX`. 这是`compare_exchange`的工作.

然后我们还要检查另一个计数器是不是也是1, 之后我们就可以立刻解锁弱指针计数器了. 如果第二个计数器也是1, 我们就知道自己对这份分配和数据拥有独占访问权, 于是可以返回一个`&mut T`.

```rust
pub fn get_mut(arc: &mut Self) -> Option<&mut T> {
    // `Acquire`与`Weak::drop`的`Release`递减相匹配, 以确保任何
    // 升级得到的指针在接下来的`data_ref_count.load`中可见.
    if arc.data().alloc_ref_count.compare_exchange(
        1, usize::MAX, Acquire, Relaxed
    ).is_err() {
        return None;
    }
    let is_unique = arc.data().data_ref_count.load(Relaxed) == 1;
    // `Release`与`downgrade`中的`Acquire`递增相匹配, 以确保在
    // `downgrade`之后对`data_ref_count`的任何修改都不会
    // 改变上面的`is_unique`结果.
    arc.data().alloc_ref_count.store(1, Release);
    if !is_unique {
        return None;
    }
    // `Acquire`与`Arc::drop`的`Release`递减相匹配, 以确保没有
    // 别的东西正在访问数据.
    fence(Acquire);
    unsafe { Some(&mut *arc.data().data.get()) }
}
```

正如你可能已经预料到的, 加锁操作(`compare_exchange`)必须使用`Acquire`内存排序, 而解锁操作(`store`)必须使用`Release`内存排序.

如果`compare_exchange`使用`Relaxed`, 那么随后对`data_ref_count`的加载就有可能看不到某个`Weak`指针刚刚升级后带来的新值, 即使`compare_exchange`已经确认所有`Weak`指针都已被`drop`.

如果`store`使用`Relaxed`, 那么前面的加载就有可能观察到一个仍然可以被降级的`Arc`的`Arc::drop`的未来结果.

获取屏障和之前一样: 它与`Arc::Drop`中的释放递减操作同步, 以确保通过原来的`Arc`克隆进行的每一次访问都发生在这新的独占访问之前.

拼图的最后一块是`downgrade`方法, 它必须检查特殊的`usize::MAX`值, 看看弱指针计数器是否被锁住, 并自旋到它解锁为止. 和`upgrade`的实现一样, 我们会使用一个比较并交换循环, 在增加计数器之前检查这个特殊值和溢出:

```rust
pub fn downgrade(arc: &Self) -> Weak<T> {
    let mut n = arc.data().alloc_ref_count.load(Relaxed);
    loop {
        if n == usize::MAX {
            std::hint::spin_loop();
            n = arc.data().alloc_ref_count.load(Relaxed);
            continue;
        }
        assert!(n < usize::MAX - 1);
        // `Acquire`与`get_mut`的释放存储同步.
        if let Err(e) =
            arc.data()
                .alloc_ref_count
                .compare_exchange_weak(n, n + 1, Acquire, Relaxed)
        {
            n = e;
            continue;
        }
        return Weak { ptr: arc.ptr };
    }
}
```

我们为`compare_exchange_weak`使用获取内存排序, 它与`get_mut`函数中的释放存储同步. 否则, 随后`Arc::drop`的效果就有可能在一个运行`get_mut`的线程解锁计数器之前就对它可见了.

换句话说, 这里的获取比较并交换操作实际上"锁住"了`get_mut`, 使它无法成功. 之后的一次`Weak::drop`可以用释放内存排序把计数器减回1, 从而再次"解锁"它.

> 注意: 我们刚才做出的`Arc<T>`和`Weak<T>`的优化实现, 与Rust标准库中包含的实现几乎完全相同.

如果我们运行和之前完全相同的测试(见前面"弱指针"一节中的"测试"), 就会看到这个优化实现同样可以编译并通过我们的测试.

> 注意: 如果你觉得为这个优化实现确定正确的内存排序很困难, 不用担心. 许多并发数据结构的正确实现都比这个简单. 这个`Arc`实现之所以被收入本章, 正是因为它在内存排序方面有着棘手的微妙之处.

## 小结(Summary)

- `Arc<T>`为一个引用计数的分配提供共享所有权.
- 通过检查引用计数器是否恰好为1, `Arc<T>`可以有条件地提供独占访问(`&mut T`).
- 增加原子引用计数器可以使用放宽操作, 但最后一次减少必须与之前所有减少同步.
- 弱指针(`Weak<T>`)可以用来避免环.
- `NonNull<T>`类型表示一个指向`T`且永不为空的指针.
- `ManuallyDrop<T>`类型可以用来通过`unsafe`代码手动决定何时`drop`一个`T`.
- 一旦涉及一个以上的原子变量, 事情就会变得复杂起来.
- 实现一个临时构造的(自旋)锁, 有时是同时操作多个原子变量的一种有效策略.

