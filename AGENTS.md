# AGENTS.md — 《Rust Atomics and Locks》中文翻译规范

本仓库是 Mara Bos《Rust Atomics and Locks: Low-Level Concurrency in Practice》(O'Reilly, 2022) 的中文翻译, 使用 mdBook 组织与构建.
本文档是翻译与写作规范, 所有新增和修改的译文必须遵守.

## 1. 项目结构

```text
rust-atomics-and-locks/
├── book.toml                    # mdBook 配置
├── src/
│   ├── SUMMARY.md               # 目录 (也是 mdBook 侧边栏)
│   ├── foreword.md              # 序(Foreword)
│   ├── preface.md               # 前言(Preface)
│   └── chapter-NN.md            # 各章, NN 两位数字 (chapter-01.md ... chapter-10.md)
├── .cache/book/                 # 原书 PDF, 不入库
├── .tmp/                        # 翻译辅助的临时数据, 不入库
└── .github/workflows/mdbook.yml # CI: 构建并发布 gh-pages
```

- 原书 PDF: `.cache/book/Rust+Atomics+and+Locks.pdf`.
- 原书全文纯文本: `.tmp/Rust+Atomics+and+Locks.txt` (另附 `-layout` 排版版), 翻译时用于检索原文措辞; 重新生成: `pdftotext .cache/book/Rust+Atomics+and+Locks.pdf .tmp/Rust+Atomics+and+Locks.txt`.
- 按章节拆分的原文: `.tmp/foreword.txt`, `.tmp/preface.txt`, `.tmp/chapter-NN.txt`, 与 `src/` 下同名章节一一对应; 书页与 PDF 页的换算为 书页 + 20 = PDF 页.
- CI 在 push 到 `main` 时执行 `mdbook build` 并发布到 `gh-pages` 分支.

### 章节对照

译名暂定, 定稿后全书统一, 以本表为准:

| 文件            | 原书章节                        | 译名                     |
| --------------- | ------------------------------- | ------------------------ |
| `foreword.md`   | Foreword                        | 序                       |
| `preface.md`    | Preface                         | 前言                     |
| `chapter-01.md` | 1. Basics of Rust Concurrency   | 第1章 Rust并发的基础     |
| `chapter-02.md` | 2. Atomics                      | 第2章 原子操作           |
| `chapter-03.md` | 3. Memory Ordering              | 第3章 内存排序           |
| `chapter-04.md` | 4. Building Our Own Spin Lock   | 第4章 构建我们自己的自旋锁 |
| `chapter-05.md` | 5. Building Our Own Channels    | 第5章 构建我们自己的通道 |
| `chapter-06.md` | 6. Building Our Own "Arc"       | 第6章 构建我们自己的"Arc" |
| `chapter-07.md` | 7. Understanding the Processor  | 第7章 理解处理器         |
| `chapter-08.md` | 8. Operating System Primitives  | 第8章 操作系统原语       |
| `chapter-09.md` | 9. Building Our Own Locks       | 第9章 构建我们自己的锁   |
| `chapter-10.md` | 10. Ideas and Inspiration       | 第10章 思路与灵感        |

## 2. 标点符号 (强制)

全文使用**英文(半角)标点**, 禁止使用全角中文标点:

| 使用       | 禁止                      |
| ---------- | ------------------------- |
| `,`        | `，` `、`                 |
| `.`        | `。`                      |
| `;`        | `；`                      |
| `:`        | `：`                      |
| `?` `!`    | `？` `！`                 |
| `(` `)`    | `（` `）`                 |
| `"` `"`    | `“` `”` `「` `」`         |
| `--`       | `——`                      |
| `...`      | `……`                      |

- 标点前不加空格, 标点后加一个空格 (句末标点后同样加空格再接下一句).
- 括号紧贴其内容, 括号外侧遵循上一条规则: 如 `栈(`stack`), 堆(`heap`).`
- 列举分隔使用 `,`, 不使用顿号 `、`: 如 `值, 变量和指针`.

## 3. 专业术语 (强制)

**保留原文, 不翻译**:

1. 代码元素: 关键字, 类型名, 函数/方法名, trait 名, 宏名, 属性, 模块/路径, crate 名, 命令行, 编译错误信息, URL, 文件名.
   一律用反引号包裹: `Box::new`, `Ordering::Relaxed`, `#[repr(C)]`, `std::thread::spawn`.
2. 工具与生态名称: Rust, Cargo, rustc, clippy, rustup, mdBook, Rustacean 等.
3. 惯用英文术语 (不译, 不加引号直写): trait, crate, token, panic, drop, unwrap, lint, monomorphization, vtable, DST 等.
   注意: trait 不译作"特征", crate 不译作"库", panic 不译作"恐慌".
   drop 不译作"释放" (Rust 的 Drop 机制统一写作 drop, 与 release 排序, 释放锁区分开):
   如 被 drop, drop 一个 Arc, drop 掉守卫; 而"释放"用于 release(释放排序/释放存储/释放锁)与 free/deallocate(释放并回收).

**概念性术语**: 译为中文, 但**首次出现时**附英文原文, 格式为 `中文(english)` (英文附注不加反引号), 后文直接用中文.
统一译法 (全书保持一致, 未列出的术语以先译章节为准).

基础术语:

| 英文                    | 译文     | 英文                    | 译文     |
| ----------------------- | -------- | ----------------------- | -------- |
| ownership               | 所有权   | borrow                  | 借用     |
| lifetime                | 生命周期 | scope                   | 作用域   |
| move                    | 移动     | copy / clone            | 复制/克隆 |
| drop                    | drop(不译) | leak                  | 泄漏     |
| variable / value        | 变量/值  | pointer / reference     | 指针/引用 |
| stack / heap            | 栈/堆    | place                   | 位置     |
| closure                 | 闭包     | iterator                | 迭代器   |
| generic / trait object  | 泛型/trait 对象 | smart pointer    | 智能指针 |
| fat pointer             | 胖指针   | shadowing               | 变量遮蔽 |
| thread                  | 线程     | concurrency / parallelism | 并发/并行 |
| exclusive / shared      | 独占/共享 | mutable / immutable    | 可变/不可变 |

本书核心术语 (并发, 原子, 锁):

| 英文                    | 译文       | 英文                    | 译文       |
| ----------------------- | ---------- | ----------------------- | ---------- |
| atomics / atomic        | 原子操作/原子 | memory ordering       | 内存排序   |
| memory model            | 内存模型   | happens-before          | 先行发生   |
| relaxed ordering        | 放宽排序   | release / acquire ordering | 释放/获取排序 |
| consume ordering        | 消费排序   | sequentially consistent | 顺序一致   |
| memory fence            | 内存屏障   | reordering              | 重排序     |
| data race               | 数据竞争   | race condition          | 竞态条件   |
| spin lock / spinning    | 自旋锁/自旋 | mutex                  | 互斥锁     |
| reader-writer lock      | 读写锁     | lock guard              | 锁守卫     |
| lock poisoning          | 锁中毒     | condition variable      | 条件变量   |
| thread parking          | 线程停放   | blocking                | 阻塞       |
| system call (syscall)   | 系统调用   | critical section        | 临界区     |
| lock-free               | 无锁       | cache coherence         | 缓存一致性 |
| cache line              | 缓存行     | read-modify-write (RMW) | 读-改-写   |
| fetch-and-modify        | 取回并修改 | compare-and-exchange    | 比较并交换 |
| reference counting      | 引用计数   | interior mutability     | 内部可变性 |
| thread safety           | 线程安全   | semaphore               | 信号量     |
| sequence lock           | 序列锁     | RCU                     | RCU(不译)  |

- 处理器指令名与 API 名保留英文: load-linked/store-conditional, futex, `os_unfair_lock` 等.
- 类型/函数名照第 3 节第 1 条用反引号保留: `Mutex`, `RwLock`, `Condvar`, `Arc`, `AtomicU32`, `UnsafeCell`, `fence`, `park`.

## 4. 代码与插图

- 代码块一律用 ` ```rust ` 包裹. **代码本身不改动** (标识符, 结构, 数值保持原样), 代码内注释翻译为中文, 注释仍用英文标点.
- 原书代码块**没有清单编号**, 不要为代码块添加 "清单 N-M" 之类编号; 正文引用按原文措辞 (如 "如下列代码所示").
- 原书插图编号为 `Figure N-M`, 统一译作 `图 N-M`, 图注写在图后: `图 4-1. 说明文字`; 正文引用写法: `如图 4-1 所示`.
- 行内代码, 类型名, 函数名等保留原样: `AtomicUsize::fetch_add`, `Ordering::Relaxed`.

## 5. 标题与结构

- 章文件: `chapter-NN.md` (NN 两位数字); 序/前言: `foreword.md`, `preface.md`.
- H1 用阿拉伯数字, 与文件名, `SUMMARY.md` 和正文引用一致: `# 第1章 Rust并发的基础`, `# 第10章 思路与灵感`.
- 节/小节用 `##` `###`; 术语型标题可附英文: `## 内存排序(Memory Ordering)`, `### 条件变量(Condition Variables)`.
- `SUMMARY.md` 条目用阿拉伯数字, 与文件名一致: `- [第N章-标题](chapter-NN.md)`.
- 正文交叉引用用阿拉伯数字: `第3章`, `见第10章`.

## 6. 正文体例

- 第二人称统一用"你", 不用"您".
- 行内代码/标识符用反引号; 强调用 `**粗体**`; 原书斜体用 `*斜体*`.
- 中文与英文/行内代码之间不加空格: 如 `在`Rust`中`.
- 原书 NOTE 旁注统一写作: `> 注意: ...`; 带标题的旁注, 标题单独一行 `> 旁注标题`, 正文续接其后.
- 翻译要求: 忠实原文, 不增删内容. 语序可为通顺而调整, 但不得改变技术含义.
- 原书的交叉引用 (如 "in Chapter 10") 需核对并改写为译本实际章节号.
- 引用原书章节名/术语时, 以本仓库已译名称为准 (对照第 1 节章节对照表和第 3 节术语表), 不要另造译名.

## 7. 工作流

- 每章一个分支 `feat-chapterNN`, 完成后合入 `main`.
- 提交信息: `feat: add chapterNN` / `fix: ...` / `chore: ...`.
- 本地预览: `mdbook serve`; 构建: `mdbook build`.
- 提交前自检:
  1. `SUMMARY.md` 链接与实际文件一致, 章节标题与第 1 节章节对照表一致;
  2. 插图编号 `图 N-M` 与原书 `Figure N-M` 对应且正文引用一致;
  3. 无全角标点;
  4. 术语与既有章节一致 (对照第 3 节术语表).
