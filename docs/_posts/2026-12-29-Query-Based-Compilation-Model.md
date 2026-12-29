---
layout: post
title: "一种基于查询的 C++ 编译模型：避免不必要的重新编译"
date: 2026-12-29 +0800
categories: C++
toc: true
mermaid: true
math: true
---

*本文原文为[英文](./Query-Based-Compilation-Model.en.html)，由 LLM 翻译为中文。如有表述不自然之处，欢迎联系指正。*

* TOC
{:toc}

## 摘要

传统的 C/C++ 编译模型中存在大量冗余的重新编译。

C++20 Modules 的出现消除了单次构建过程中对头文件的重复编译与解析，但它并没有消除不同次构建之间不必要的重新编译。

为了解决这个问题，我们设计了一种新的基于查询的编译模型（Query-Based Compilation Model），能够精确追踪依赖关系，仅在必要时重新编译文件。我们在下游工具链中完成了该方案的实现。为了评估这一方案的实际效果，我们在一个真实的 C/C++ 代码量约 700 万行的大型项目（隶属于一个约 1500 万行的多语言 Monorepo）上进行了测试，选取了连续 200 个真实 Commit，并在开启构建缓存的条件下模拟真实开发场景中的影响。

测试结果表明：
- 在端到端统计中，C++ 编译任务数量减少了 **64.0%**，C++ 编译的关键路径耗时减少了 **61.7%**。
- 如果排除掉查询机制在设计上本就不覆盖的场景（具体定义见后文），C++ 编译任务数量（含链接）减少了 **89.2%**，C++ 编译的关键路径耗时（含链接）减少了 **84.6%**。

## 快速示例

```C++
// M.cppm
export module M;
export int foo() { return 1; }
export int bar() { return 2; }
export int baz() { return 3; }
```

```C++
// a.cpp
import M;
int use_a() { return foo(); }
```

```C++
// b.cpp
import M;
int use_b() { return bar(); }
```

在传统方式下，如果我们修改了 `baz()` 的实现，或者在模块 `M` 中新增了另一个函数，`a.cpp` 和 `b.cpp` 都可能被重新编译。

而在我们的新方案下，无论修改 `baz()`、在 `M` 中添加新的无关函数，甚至修改 `foo()` 或 `bar()` 的函数体实现，只要它们对应的接口没有变化，`a.cpp` 和 `b.cpp` 都不会被重新编译。

这意味着，即使我们从 `M` 中删除了 `foo()`，依然不需要重新编译 `b.cpp`。

## 动机

在实际开发中，上游模块（这里指逻辑上的模块，实践中也可以是头文件）通常包含很多组件，而大量下游模块实际上只依赖于其中的特定组件，而非整个模块。然而，在当前的 C/C++ 编译模型中，一旦上游模块发生变化，无论变更的组件是否会影响下游，所有下游模块都会被重新构建。

```mermaid
flowchart TD
    M["上游模块 M：仅修改了函数 g"]:::changed

    M --> A["TU A · 未使用 g<br/>重新编译"]:::changed
    M --> B["TU B · 未使用 g<br/>重新编译"]:::changed
    M --> C["TU C · 未使用 g<br/>重新编译"]:::changed
    M --> D["TU D · 未使用 g<br/>重新编译"]:::changed
    M --> E["TU E · 使用了 g<br/>重新编译"]:::changed

    A --> A1["输出未变化"]:::unchanged
    B --> B1["输出未变化"]:::unchanged
    C --> C1["输出未变化"]:::unchanged
    D --> D1["输出未变化"]:::unchanged
    E --> E1["输出已更新"]:::updated

    classDef changed fill:#fdf2f2,stroke:#b91c1c,color:#991b1b,font-weight:bold
    classDef unchanged fill:#fefce8,stroke:#a16207,color:#854d0e,font-weight:bold
    classDef updated fill:#eff6ff,stroke:#1d4ed8,color:#1e40af,font-weight:bold
    linkStyle 0,1,2,3,4 stroke:#b91c1c,stroke-width:2px
```

显然，这造成了巨大的浪费。我们希望引入一种机制来解决这个问题，从而达到如下效果：

```mermaid
flowchart TD
    M["上游模块 M：仅修改了函数 g"]:::changed

    M --> A["TU A · 未使用 g<br/>依赖哈希未变"]:::reused
    M --> B["TU B · 未使用 g<br/>依赖哈希未变"]:::reused
    M --> C["TU C · 未使用 g<br/>依赖哈希未变"]:::reused
    M --> D["TU D · 未使用 g<br/>依赖哈希未变"]:::reused
    M --> E["TU E · 使用了 g<br/>依赖哈希变化"]:::changed

    A --> A1["复用缓存产物"]:::reused
    B --> B1["复用缓存产物"]:::reused
    C --> C1["复用缓存产物"]:::reused
    D --> D1["复用缓存产物"]:::reused
    E --> E1["重新编译"]:::changed

    classDef changed fill:#fdf2f2,stroke:#b91c1c,color:#991b1b,font-weight:bold
    classDef reused fill:#ecfdf5,stroke:#047857,color:#065f46,font-weight:bold
    linkStyle 0,1,2,3 stroke:#047857,stroke-width:2px
    linkStyle 4 stroke:#b91c1c,stroke-width:2px
    linkStyle 5,6,7,8 stroke:#047857,stroke-width:1.5px
    linkStyle 9 stroke:#b91c1c,stroke-width:1.5px
```

## 整体架构设计

本节将从高层次介绍基于查询的编译模型的设计与实现。我们将这套机制称为“Rebuild Query（重建查询）”。

核心思想是让编译器为每个 TU 中的各个实体计算哈希值，以表征其语义等价性；构建系统随后保存这些不同实体的依赖哈希。当构建系统准备重新编译某个 TU 时，它会先向编译器发起查询，判断能否直接复用缓存产物，还是确实需要重新编译。

```mermaid
flowchart TD
    subgraph B1["首次构建（冷启动 / 缓存未命中）"]
        direction LR
        Src1["TU 源码 (.cpp / .cppm)<br/>+ 上游 BMI (.pcm)"] --> C1["编译器"]
        C1 --> Out1["缓存产物<br/>(.o / .pcm)"]
        C1 --> Snap1["tu-snapshot<br/>（实体依赖哈希）"]
    end

    subgraph B2["增量构建（上游 BMI 发生变化）"]
        direction TB
        Up["新的上游 BMI (.pcm)"] --> BS["构建系统"]
        Snap1 -.->|"缓存的 snapshot"| BS
        BS -->|"Rebuild Query<br/>(tu-snapshot + 新 BMI)"| Q["编译器查询"]
        Q --> Dec{"所依赖的实体哈希<br/>是否有变化？"}
        Dec -->|"否 (needsRebuild = false)"| Reuse["复用缓存的 .o / .pcm"]:::reused
        Dec -->|"是 (needsRebuild = true)"| Recomp["重新编译 TU 并<br/>更新缓存与 Snapshot"]:::changed
        Out1 -.->|"缓存复用"| Reuse
    end

    classDef changed fill:#fdf2f2,stroke:#b91c1c,color:#991b1b,font-weight:bold
    classDef reused fill:#ecfdf5,stroke:#047857,color:#065f46,font-weight:bold
    linkStyle 6 stroke:#047857,stroke-width:2px
    linkStyle 7 stroke:#b91c1c,stroke-width:2px
```

### 头文件还是 C++20 Named Modules？

在我们的实验中，这一机制仅针对 C++20 Named Modules 实现。但从技术上讲，它并不仅限于 C++20 Named Modules，同样可以应用于头文件。不过 C++20 Named Modules 的特性天然为我们提供了编译隔离的能力。

如果要在头文件上实现相同机制，我们需要先对头文件的编译进行隔离，并且小心地为头文件中的每个实体计算 Identity Hash。这在概念上与 Header Units 或 Clang 的 Explicit Modules 是一致的。

技术上支持 Header Units 是可行的，但我们的实验中尚未覆盖这一部分。

在接下来的章节中，我们仅讨论 C++20 Named Modules。

## 实现设计

### Clang 序列化机制改造

熟悉当前 Clang 中 C++20 Modules 序列化细节的读者可能会立刻意识到：在现有架构下，这种做法根本不可能成立。

当前的模块序列化模型从根本上禁止这种行为，因为它是不安全的。目前，Clang 的序列化机制是通过**索引（Index）**来引用其他实体的。

举个例子：

```C++
// M.cppm
export module M;
export int foo() { return 1; }
export int bar() { return 2; }
export int baz() { return 3; }
```

Clang 可能会给实体 `foo()` 分配索引 `1`，给实体 `bar()` 分配索引 `2`。

再看使用方：

```C++
// b.cppm
export module B;
import M;
export inline int use_b() { return bar(); }
```

此时 Clang 会给对模块 `M` 的依赖分配索引 `1`，而对 `bar()` 的引用在模块 `B` 的 BMI 中会被记录为 `(1, 2)`。

也就是说，在反序列化模块 `B` 中的 `use_b()` 时，Clang 会去模块 `B` 的第 1 个依赖模块中查找第 2 个声明。由于模块 `B` 的 BMI 中记录了一张依赖模块表，仅凭模块 `B` 的 BMI 我们可以确定第 1 个依赖模块就是 `M`。

然而，如果不查看模块 `M` 的 BMI，我们根本无法确定索引 `2` 在模块 `M` 中究竟指向哪个实体。

这意味着，在没有同步更新下游模块 `B` 的 BMI 的情况下，直接替换上游模块 `M` 的新 BMI 从根本上是不安全的。

因此，我们前文描述的思路与当前 Clang Modules 的序列化模型是根本不兼容的。

为了解决这个问题，我们需要将这种脆弱的基于索引的关联，改造为稳定的关联方式，同时至少要保持读取端（Reader）的性能。遵循 Clang 序列化的设计原则，我们可以把更多工作放到写入端（Writer），而让读取端尽可能轻量。

改造前，实体引用是一个 64 位整数：高 32 位为模块索引，低 32 位为该模块内的实体索引。

```mermaid
flowchart LR
    subgraph ref["64 位实体引用"]
        direction LR
        A["module index<br/>(32 bits)"] --- B["entity index<br/>(32 bits)"]
    end
```

现在，我们将其替换为一个特殊的 64 位整数：高 32 位为 0，低 32 位的最高位为标志位 1，其余低 31 位存储一个索引，指向当前 BMI 内部的 Entity Info 列表。

```mermaid
flowchart TB
    subgraph ref["64 位实体引用 (DeclInfoID)"]
        direction LR
        Z["0<br/>(未使用, 32 bits)"] --- F["1<br/>(标志位, bit 31)"] --- I["entity info index<br/>(31 bits)"]
    end

    subgraph arr["Entity Info 列表（位于 BMI 内）"]
        direction LR
        E0["Entity Info [0]"] --- E1["Entity Info [idx]"] --- E2["..."] --- EN["Entity Info [N]"]
    end

    I --> E1
```

Entity Info 是一个包含实体 Identity Hash 和声明名称（DeclarationName）的结构体。Identity Hash 用于在全局范围内高效查找对应的实体。声明名称并非查找所必需，但对调试和报错信息非常有帮助——例如，如果通过 Identity Hash 找不到某个声明，我们可以明确报告缺失了什么；调试时也可以校验最终反序列化出的声明是否具有相同的名称。

```mermaid
flowchart LR
    subgraph info["Entity Info"]
        direction LR
        H["Hash"] --- D["DeclarationName（可选）"]
    end
```

这里的 Entity Info 列表收集了当前 BMI 中所引用的全部实体。

对于 BMI 内部定义的所有本地实体，我们同样会为其生成 Entity Info，并维护一张从哈希值到本地实体索引的双向映射表。

在反序列化阶段，Reader 可以先将 entity info index 转换为哈希值，再在所有已加载模块的本地实体映射表中查找该哈希值，从而得到对应的索引。这样一来，在运行时新机制就无缝退化回了旧机制，既能避免引入更多 Bug，又能避免额外的运行时性能损失。

```mermaid
flowchart TB
    subgraph BMI["每个 BMI 内部的数据结构"]
        direction LR
        InfoList["Entity Info 列表<br/>entity info index -> (Hash, 可选名称)"]
        HashMap["本地实体映射表<br/>Hash -> Local Entity Index"]
    end

    subgraph Deser["反序列化（Reader）"]
        direction TB
        NewRef["新引用格式 (DeclInfoID)<br/>(flag = 1 | entity info index)"]
        Step1["1. 将 entity info index 转换为 64 位 Hash"]
        Step2["2. 在所有本地实体映射表中查找该 Hash"]
        OldRef["运行时：GlobalDeclID<br/>(module index | local entity index)"]

        NewRef --> Step1 --> Step2 --> OldRef
    end

    InfoList -.-> Step1
    HashMap -.-> Step2
```

以下是几项关键设计权衡：

- **必须使用 64 位哈希，不能使用 32 位哈希**：32 位哈希空间约为 $2^{32} \approx 4.29 \times 10^9$。对于 50 万个实体，哈希冲突的期望次数高达 29.1，至少发生一次冲突的概率几乎为 100%，而真实大型项目很容易达到这一实体规模。改用 64 位哈希后，冲突期望次数降至 $6.8 \times 10^{-9}$。
- **不在实体索引或 Entity Info 中记录模块索引**：我们希望把一个实体从 `M:partA` 移动到 `M:partB` 时，不会对模块 `M` 的使用者造成重声明或重建。模块 `M` 本身的语义信息已经编码在哈希值之中。
- **哈希只计算一次**：需要记录哈希值的 Reader 无需重新计算，只需通过全局索引从双向映射表中直接获取即可，从而把繁重的计算留在 Writer 端。

完成这项重构之后，在不修改下游 BMI 的前提下替换底层 BMI 在技术上就成为可能了。

### Impact Hash（影响哈希）

上述设计引入了 Identity Hash，但仅有 Identity Hash 是不够的。为了判断是否需要重新编译，我们进一步引入了 Impact Hash。

Identity Hash 解决的是“两个引用是否指向同一个实体”的问题；而 Impact Hash 解决的是“该实体的变更是否会影响下游用户”的问题。

例如：

```C++
inline int foo() { return 1; }
```

与

```C++
inline int foo() { return 2; }
```

具有相同的 Identity Hash，但拥有不同的 Impact Hash。

下面这个例子或许更加直观：

```C++
export module M;
export struct Widget { int x; };
```

```C++
// B.cppm
export module B;
import M;
export void take(Widget *w);
```

现在我们将模块 `M` 修改为：

```C++
export module M;
export struct Widget { int x; int y; };
```

即便不了解任何实现细节，凭直觉也能看出此时不重新编译模块 `B` 是完全合法的。

这个例子很好地说明了为什么我们要区分 Identity Hash 和 Impact Hash：在模块 `B` 中，我们并不需要依赖 `Widget` 的完整布局 Impact Hash。

再看一个更完整一点的例子：

```C++
export module M;
export struct Widget { void foo(); };
```

```C++
// B.cppm
export module B;
import M;
export void take(Widget *w) {
    w->foo();
}
```

这里模块 `B` 使用了 `Widget` 的一个成员函数，于是我们记录依赖为 `(Widget, foo)`。当执行 Rebuild Query 时，编译器只需检查 `(Widget, foo)` 是否发生变化；只要它没变，即便我们在 `Widget` 中新增了其他模块 `B` 未使用的成员，也不需要重新编译模块 `B`。

### Snapshot（依赖快照）

为了精确描述依赖关系，编译器会为每个导入了模块的 TU 生成一份 snapshot 文件。

```mermaid
flowchart LR
    Src[".cpp / .cppm"] --> Compiler["编译器"]
    Compiler --> Obj[".o"]
    Compiler --> PCM[".pcm（对于 .cppm）"]
    Compiler --> Snap["tu-snapshot"]
```

在 snapshot 文件中，我们记录了该编译单元与所导入模块单元之间的依赖关系。

每条依赖被建模为一个五元组：`(ModuleUnit, Identity Hash, Impact Hash, Kind, Lookup Recipe)`。

想要用文字精确、穷尽地描述整套依赖建模机制非常困难，直接阅读源码或许更容易看出所有细节。下面我将通过几个示例来阐释核心概念与设计原则。

#### 示例 1：展示直觉的简单案例

```C++
// M.cppm
export module M;
export int foo(int x = 42);

// a.cpp
import M;
int g() { return foo(); }
```

此时我们将 `a.cpp` 对 `M.cppm` 的依赖建模为两个元组：

```
{ kind: "function",         module_unit: "M", identity: hash(M::foo(int)),     impact: 0x1111,  lookup_recipe: null }
{ kind: "default_argument", module_unit: "M", identity: hash(M::foo, param#0), impact: 0x2222,  lookup_recipe: null }
```

其中 `default_argument` 的 Impact Hash 包含了默认参数的值。因此当默认参数发生修改时，对应的 Impact Hash 会随之改变，编译器就会告诉构建系统：需要重新编译！

#### 示例 2：类的不同依赖类型

```C++
// M.cppm
export module M;
export struct Widget {
  int x;
  void foo();
};

// a.cpp - 仅使用指针（观察 type_category）
import M;
Widget *p = nullptr;

// b.cpp - 仅关心内存布局（观察 class_layout）
import M;
int s = sizeof(Widget);

// c.cpp - 按值传递，依赖调用约定与 ABI（观察 class_abi）
import M;
extern void sink(Widget w);
void call(Widget w) { sink(w); }

// d.cpp - 仅查询类型特征（观察 class_property）
import M;
static_assert(__is_aggregate(Widget));
static_assert(__is_trivially_copyable(Widget));

// e.cpp - 调用特定成员函数（观察 type_category + member_lookup）
import M;
void use(Widget *w) { w->foo(); }
```

它们对应的依赖记录如下：

```C++
// a.cpp
{ kind: "type_category",  module_unit: "M", identity: hash(Widget),  impact: 0x1111 }

// b.cpp
{ kind: "class_layout",   module_unit: "M", identity: hash(Widget),                   impact: 0x2222 }

// c.cpp
{ kind: "class_abi",      module_unit: "M", identity: hash(Widget),      impact: 0x3333 }

// d.cpp
{ kind: "class_property", module_unit: "M", identity: hash(Widget), impact: 0x4444 }

// e.cpp
{ kind: "type_category",  module_unit: "M", identity: hash(Widget),  impact: 0x1111 }
{ kind: "member_lookup",  module_unit: "M", identity: hash(Widget, "foo"),            impact: 0x5555,
  member_lookup: { record_module: "M", record_identity: hash(Widget), name: "foo" } }
```

我们设计了不同种类（Kind）的依赖，以尽可能精细地刻画真实依赖关系，最大限度避免不必要的重新编译。

看 `a.cpp` 的例子：

```C++
import M;
Widget *p = nullptr;
```

其依赖为：

```
{ kind: "type_category",  module_unit: "M", identity: hash(Widget),  impact: 0x1111 }
```

这里只用到了指针。只要 `Widget` 的类型类别不变，增删成员都不会产生影响。这里的类别（category）指 `Widget` 究竟是 class/struct、union、enum 还是 scoped enum。

这也表明，Impact Hash 实际上是一个二元函数而非一元函数：

```
ImpactHash(Entity, Kind)
```

再看 `b.cpp` 的例子：

```C++
import M;
int s = sizeof(Widget);
```

其依赖为：

```
{ kind: "class_layout",   module_unit: "M", identity: hash(Widget),                   impact: 0x2222 }
```

这里其实只用到了 `Widget` 的大小。但为了避免引入过多过细的依赖种类，我们没有单独定义 `class_size`，而是使用了粒度稍粗的 `class_layout` 来建模类的内存布局。

`class_layout` 会计算类中每个非静态数据成员的类型和偏移量（以及类的对齐与大小）。因此增删成员函数不会改变其 Impact Hash，而增删非静态数据成员则会触发变化。

所以，即便 `Widget` 的总大小不变但内部布局变了，上述例子仍会触发重新编译——虽然严格来说这可能并非必须，但这是设计上的合理权衡。

再看 `c.cpp` 的例子：

```C++
import M;
extern void sink(Widget w);
void call(Widget w) { sink(w); }
```

其依赖为：

```
{ kind: "class_abi",      module_unit: "M", identity: hash(Widget),      impact: 0x3333 }
```

`class_abi` 建模了类的 ABI 影响。它包含 `class_layout`，并进一步涵盖 ABI 相关属性（如 `[[clang::trivial_abi]]`、`canPassInRegisters`、`isParamDestroyedInCallee` 等）、所有虚函数的接口与顺序、`final` / `isPolymorphic` / `isAbstract`、各特殊成员函数是否 trivial 等信息。

再看 `d.cpp` 的例子：

```C++
import M;
static_assert(__is_aggregate(Widget));
static_assert(__is_trivially_copyable(Widget));
```

其依赖为：

```
{ kind: "class_property", module_unit: "M", identity: hash(Widget), impact: 0x4444 }
```

`class_property` 建模编译期类型属性，如 `isEmpty`、`isAggregate`、`isStandardLayout`、`isPolymorphic`、`isAbstract`、`isTriviallyRelocatable`、`hasUserDeclaredConstructor`/`Destructor` 等。它与 `class_abi` 之间并不互斥。

最后看 `e.cpp` 的例子：

```C++
import M;
void use(Widget *w) { w->foo(); }
```

其依赖为：

```
{ kind: "type_category",  module_unit: "M", identity: hash(Widget),  impact: 0x1111 }
{ kind: "member_lookup",  module_unit: "M", identity: hash(Widget, "foo"),            impact: 0x5555,
  lookup_recipe: { record_module: "M", record_identity: hash(Widget), name: "foo" } }
```

这里引入了 `member_lookup` 类型，用于建模对 `Widget::foo` 的名字查找依赖。比如我们给 `Widget` 新增了一个重载函数 `foo(int)`，即便在这个具体场景下其实可以不重新编译，`member_lookup` 的 Impact Hash 依然会变化，因为我们建模的是“名字查找结果集合”本身。

针对这种特例当然还可以做得更精确，但我们的总体原则是：**多编译一些本不需要重编的文件是可以接受的，而漏掉任何必须进行的重编则属于严重 Bug**。在实现中，我们大量采用了类似的保守回退（fallback）策略。

#### 示例 3：函数重载（Overload）

例如：

```C++
// M.cppm
export module M;
export namespace ns {
  inline void f(long) { /* body 1 */ }
}

// N.cppm
export module N;
export namespace ns {
  inline void f(double) { /* body 2 */ }
}

// P.cppm
export module P;
export namespace ns {
  struct Tag {
    operator long() const { return 0; }
  };
}

// Q.cppm
export module Q;
```

```C++
// a.cpp
import M;
import N;
import P;
import Q;
void use_a(ns::Tag t) {
  ns::f(1L);
  f(t);     
}

// b.cpp
import M;
import N;
import Q;
void use_b() {
  ns::f(1.0);
}
```

对应的依赖记录为：

```
// a.cpp (imports M, N, P)
{ kind: "overload",  scope: "ns", name: "f", impact: 0x3333 }   // {M::f(long), N::f(double)}
{ kind: "function",  module: "M", identity: ID(M::ns::f(long)),            impact: 0xaaaa }
{ kind: "class_abi", module: "P", identity: ID(P::ns::Tag),                impact: 0xcccc }
{ kind: "function",  module: "P", identity: ID(P::ns::Tag::operator long), impact: 0xdddd }


// b.cpp (imports M, N)
{ kind: "overload", scope: "ns", name: "f", impact: 0x3333 }   // same set {M::f(long), N::f(double)}
{ kind: "function", module: "N", identity: ID(N::ns::f(double)), impact: 0xbbbb }
```

`overload` 依赖类型追踪的是该查找作用域下的函数接口集合。

这意味着，如果我们只修改 `ns::f(double)@N` 的函数体，上述 `overload` 哈希不会变化，而 `ns::f(double)@N` 自身的 Impact Hash 会变化；结果就是 `a.cpp` 无需重编，只有 `b.cpp` 会重新编译。

而如果我们把模块 `Q` 修改为：

```C++
export module Q;
export namespace ns {
  inline void f(char) { /* body 3 */ }
}
```

`ns::f` 的 `overload` 哈希就会发生变化，于是 `a.cpp` 和 `b.cpp` 都会重新编译。

## 实现与开源分支

- Clang：[clang-rebuild-query](https://github.com/ChuanqiXu9/llvm-project/tree/clang-rebuild-query)
- Bazel：[clang-rebuild-query](https://github.com/PikachuHyA/bazel/tree/clang-rebuild-query)
- Rules_cc：[clang-rebuild-query](https://github.com/PikachuHyA/rules_cc/tree/clang-rebuild-query)

坦白地说，具体实现代码中有很大比例是由 AI 生成的，但整体架构设计完全出自我们自己。此外，上述公开分支是从我们用于实际实验的真实工具链中 cherry-pick 出来的。

顺带一提，我们是独立提出这一思路的，后来才了解到这在编程语言领域并非全新概念，甚至早已相当成熟——例如 Rust、Zig 和 Haskell 中都有类似机制。从另一个角度看，这也恰恰印证了该方向本身的合理性。

### 编译器接口

当我们调用 Clang 编译一个导入了模块单元的 TU 时，可以通过 `-ftu-snapshot-output=<path>` 让编译器为该 TU 生成对应的 TUSnapshot，例如：

```
$ clang++ -std=c++20 -c a.cpp -o a.o \
     -fmodule-file=M=M.pcm \
     -ftu-snapshot-output=a.snapshot
```

`.snapshot` 文件采用 LLVM bitcode 格式。如果需要更易读的格式，可以传入 `-ftu-snapshot-format=json` 生成 JSON 格式的快照。顺便一提，我们最初使用的就是 JSON，但后来发现生成的 snapshot 文件体积非常大。

当构建系统打算重新编译某个 TU 且发现已有对应的 snapshot 时，可以先调用编译器执行查询：

```
$ clang++ -std=c++20 -query-module-rebuild-info \
        -fmodule-rebuild-query-snapshot=a.snapshot \
        -fmodule-file=M=M.new.pcm \
        [-fmodule-rebuild-query-unchanged-modules=unchanged.json] \
        [-fmodule-rebuild-query-reasons] \
        a.cpp
```

其中 `-fmodule-rebuild-query-unchanged-modules=unchanged.json` 是一项优化提示，用于告知编译器哪些已知未发生变化的模块单元可以跳过加载，从而降低查询开销。

`[-fmodule-rebuild-query-reasons]` 用于让编译器输出判定某个单元需要重新编译的具体原因。

如果编译器认为无需重新编译，上述调用会返回：

```json
{
  "version": 1,
  "needs_rebuild": false
}
```

如果需要重新编译，输出中的 `"needs_rebuild"` 则为 `true`。

在开启 `[-fmodule-rebuild-query-reasons]` 时，可能的输出示例如下：

```json
{
  "version": 1,
  "needs_rebuild": true,
  "reasons": [
    {
      "kind": "decl-impact-changed",
      "module_unit": "M",
      "identity": "0x7f3a91c04b28e5d1",
      "decl_kind": "function",
      "display_name": "foo",
      "source": "sema",
      "detail": "function-impact-changed"
    }
  ]
}
```

```json
{
  "version": 1,
  "needs_rebuild": true,
  "reasons": [
    {
      "kind": "decl-missing",
      "module_unit": "M",
      "identity": "0x7f3a91c04b28e5d1",
      "decl_kind": "function",
      "display_name": "foo",
      "source": "sema",
      "detail": "decl-impact-missing"
    }
  ]
}
```

```json
{
  "version": 1,
  "needs_rebuild": true,
  "reasons": [
    {
      "kind": "module-missing",
      "module_unit": "M",
      "display_name": "M",
      "detail": "module-file-not-found-for:M"
    }
  ]
}
```

这对排查和调试非常有帮助。

## 实验环境与设置

通过修改依赖树底层的一行注释，或者添加一个没人调用的新函数，很容易构造出让这套技术提速 100 倍、1,000 倍甚至更多的“理想案例”。但这并不能代表真实世界的开发场景。

为了衡量该技术在现实工程中的真实收益，而非依赖人工构造的用例，我们在内部真实大型项目上选取了连续 200 个 Commit 进行实验。第 1 个 Commit 作为冷启动构建，后续 Commit 模拟日常增量变更，全过程开启构建缓存。

该项目共包含 **约 46,000 个受追踪文件**，总代码量 **约 1,500 万行**。C 和 C++ 是核心代码，分布在 **20,590 个文件中，共约 700 万行**（不含 Bazel 在编译期拉取的第三方依赖），此外还包含大量 Python、SQL、Java、Rust、Go 以及 Protocol Buffers 代码。

其中已完成 C++20 Modules 改造的代码约 250 万行，C 语言子项目约 170 万行，其余 C++ 代码来自我们深度定制的外部开源项目——为了方便与各自的上游仓库同步，我们刻意没有将它们改写为 C++20 Modules。

此外，我们在项目中早已长期开启了 Reduced BMI。

在这 200 个 Commit 中，第 1 个是无缓存的冷启动构建，另有 1 个 Commit 本身存在编译失败，因此我们最终对比了其余 198 个可比 Commit。

正确性方面，所有测试全部通过；我们还对比了生成二进制文件的 `.text` 段，结果显示二者按位完全一致（bitwise equal）。

实验运行在一台 96 核机器上。

## 实验结果

冷启动（Cold Start）：

| 指标 | Baseline | Rebuild Query | 变化 |
|---|---:|---:|---:|
| Wall-clock 时间 | 2,287.3 s (38.1 min) | 2,333.3 s (38.9 min) | +2.0% |
| 总 CPU 时间 | 42.44 CPU·h | 45.14 CPU·h | +6.3% |
| C++ 编译 + 链接总 CPU 小时 | 32.83 CPU·h | 34.88 CPU·h | +6.2% |

在冷启动场景下，编译耗时略有增加。这完全在预期之内，因为我们在编译器侧增加了不少额外工作。但下面的增量构建数据表明，这些开销是完全值得的。

端到端增量构建结果（198 个可比 Commit）：

| 指标 | Baseline | Rebuild Query | 变化 |
|---|---:|---:|---:|
| **总 Wall-clock 时间** | **12.97 h** | **8.50 h** | **-34.4%** |
| 平均每次 Commit 的 Wall-clock 时间 | 235.8 s (3.93 min) | 154.6 s (2.58 min) | -34.4% |
| Wall-clock 时间 P50 / P75 / P90 / P95 | 54.6s / 292.0s / 908.9s / 1,026.7s | 49.0s / 156.1s / 484.0s / 598.2s | -10.3% / -46.5% / **-46.7%** / -41.7% |
| **总 CPU 时间** | **813.07 CPU·h** | **539.88 CPU·h** | **-33.6%** |
| **C++ 构建任务总数（编译 + 链接）** | **263,807** | **94,998** | **-64.0%** |
| — C++ 编译任务 | 262,388 | 93,805 | **-64.2%** |
| &nbsp;&nbsp;&nbsp;&nbsp;— C++ TU 编译 | 183,562 | 79,125 | -56.9% |
| &nbsp;&nbsp;&nbsp;&nbsp;— C++20 BMI 编译 | 78,826 | 14,680 | -81.4% |
| — C++ 链接 / 归档任务 | 1,419 | 1,193 | -15.9% |
| **C++ 编译 + 链接总 CPU 小时** | **801.27 CPU·h** | **427.44 CPU·h** | **-46.7%** |
| — C++ 编译工作量（TU + BMI） | 799.48 CPU·h | 425.78 CPU·h | -46.7% |
| — C++ 链接 / 归档工作量 | 1.79 CPU·h | 1.66 CPU·h | -7.4% |
| **总关键路径时间** | **9.64 h** | **4.93 h** | **-48.9%** |
| **C++ 关键路径时间（编译 + 链接）** | **8.72 h** | **3.34 h** | **-61.7%** |
| — 关键路径上的 C++ 编译 | 8.17 h | 2.66 h | -67.5% |
| — 关键路径上的 C++ 链接 | 0.54 h | 0.68 h | +26.1% |

可以看到，C++ 编译任务数量减少了 64%，C++ 编译的关键路径时间减少了 61.7%。

顺便说明一下，关键路径上的 C++ 链接时间看似上升了（+26.1%），这很可能是关键路径转移（critical-path shift）导致的，因为总链接任务数和总链接时间实际上都是下降的。

同时也能注意到，总 Wall-clock 时间的降幅小于 C++ 编译任务数的降幅，一个重要原因是查询本身的开销。在上述实验中，共触发了 187,734 次查询调用，平均每次耗时 1.37 秒。尽管缓存复用率高达 89.8%，但查询的总体开销依然偏高。我们已经做了大量优化，不过仍然存在进一步优化的空间。查询的主要耗时在于编译器需要加载所有相关 BMI 并执行许多复杂的查询操作。

另外，仓库中还包含一些不受 Rebuild Query 机制影响的非模块化子项目。在 198 个 Commit 中过滤掉这些子项目后，结果如下：

| 指标（模块化子项目，$n = 198$） | Baseline | Rebuild Query | 变化 |
|---|---:|---:|---:|
| **C++ 构建任务总数（编译 + 链接）** | **223,093** | **55,810** | **-75.0%** |
| — C++ 编译任务（TU + BMI） | 221,973 | 54,919 | -75.3% |
| · C++ TU 编译 | 143,147 | 40,239 | -71.9% |
| · C++20 BMI 编译 | 78,826 | 14,680 | -81.4% |
| — C++ 链接 / 归档任务 | 1,120 | 891 | -20.4% |
| **C++ 编译 + 链接总 CPU 小时** | **551.89 CPU·h** | **175.24 CPU·h** | **-68.2%** |
| — C++ 编译工作量（TU + BMI） | 550.90 CPU·h | 174.37 CPU·h | -68.3% |
| · C++ TU 编译工作量 | 454.18 CPU·h | 150.71 CPU·h | -66.8% |
| · C++20 BMI 编译工作量 | 96.72 CPU·h | 23.66 CPU·h | -75.5% |
| — C++ 链接 / 归档工作量 | 0.99 CPU·h | 0.87 CPU·h | -12.3% |
| **C++ 关键路径时间（编译 + 链接）** | **7.73 h** | **1.82 h** | **-76.5%** |
| — 关键路径上的 C++ 编译 | 7.43 h | 1.60 h | -78.5% |
| — 关键路径上的 C++ 链接 | 0.31 h | 0.22 h | -26.5% |

可以看到数据更加亮眼：四分之三的 C++ 编译任务被直接跳过，关键路径时间和总编译时间均减少了约 68% 到 76%。

此外，我们也很好奇在完全落入 Rebuild Query 设计范围内的变更上效果如何。于是我们按照以下条件做了进一步过滤：

- 变更未修改构建配置（例如如果某次变更升级了编译器或增改了编译选项，无论如何都必须重新编译）。
- 忽略非 C++20 Modules 子项目中的任务。

| 指标（设计覆盖范围） | Baseline | Rebuild Query | 变化 |
|---|---:|---:|---:|
| **C++ 构建任务总数（编译 + 链接）** | **139,004** | **14,985** | **-89.2%** |
| — C++ 编译任务（TU + BMI） | 138,335 | 14,503 | **-89.5%** |
| · C++ TU 编译 | 89,558 | 12,526 | -86.0% |
| · C++20 BMI 编译 | 48,777 | 1,977 | **-95.9%** |
| — C++ 链接 / 归档任务 | 669 | 482 | -28.0% |
| **C++ 编译 + 链接总 CPU 小时** | **343.43 CPU·h** | **54.22 CPU·h** | **-84.2%** |
| — C++ 编译工作量（TU + BMI） | 342.85 CPU·h | 53.75 CPU·h | -84.3% |
| · C++ TU 编译工作量 | 284.15 CPU·h | 49.34 CPU·h | -82.6% |
| · C++20 BMI 编译工作量 | 58.69 CPU·h | 4.40 CPU·h | -92.5% |
| — C++ 链接 / 归档工作量 | 0.58 CPU·h | 0.48 CPU·h | -18.4% |
| **C++ 关键路径时间（编译 + 链接）** | **5.02 h** | **0.77 h** | **-84.6%** |
| — 关键路径上的 C++ 编译 | 4.82 h | 0.64 h | -86.7% |
| — 关键路径上的 C++ 链接 | 0.20 h | 0.13 h | -32.7% |

结果相当令人振奋：我们减少了近 90% 的 C++ 编译任务，编译耗时降低了约 85%。

## 若干讨论

### 调试行号信息与源码位置（Debug Line Info / Source Location）

这或许是整个方案中最棘手的部分。看下面这个例子：

```C++
export module M;

export inline int foo() {
    return 42;
}
```

```C++
// test.cpp
import M;
int test() {
    return foo();
}
```

假设在编译 `test.cpp` 时，`foo()` 的函数体被内联进了 `test.o`，并且对应的调试信息（行号表）也记录在了 `test.o` 中。

现在我们在模块 `M` 中增加一行空行：

```C++
export module M;


export inline int foo() {
    return 42;
}
```

在我们的机制下，`test.cpp` 不会被重新编译，但 `test.o` 中记录的调试行号信息将不再准确。

类似的问题也会出现在 `__LINE__` 宏或 `std::source_location` 上，它们常被用于日志和调试。幸运的是，类似下面这样的情形相对容易检测：

```C++
export module M;
export inline int foo() { return __LINE__; }
```

在函数定义前新增空行后，编译器从技术上是可以检测到这一变化的。但遗憾的是，如果这类代码位于模板内部，一次行号变动就会导致该模板的所有实例化失效，进而引发大规模重新编译——而现实中 `__LINE__` 和 `std::source_location` 的大量用法其实都只是为了打日志。

可能的权衡方案有两种：

1. 如果完全无法容忍这类行号偏差，那么该技术的实用价值就会大打折扣（因为隐式模板实例化本质上也是 inline 的）。
2. 对于调试信息，或许未来可以设计新机制来修正；而在现阶段，可以主要在日常开发过程中启用该机制，在正式发布前再执行一次完整的干净构建。

### 是否应该导入非内联函数的函数体

此前我们在 SG15 中讨论过：是否应该从其他 BMI 中导入非内联函数（这里指链接属性意义上的 non-inline）的函数体。当时的结论是不应当导入，因为这会破坏 ABI 边界。我们的实验也表明，在真实项目中开启 ThinLTO 后，性能影响微乎其微——事实上我们还观察到了轻微的性能提升，尽管尚未完全弄清原因。

并非所有人都认同这一决定，有人认为这会损害性能，而且并非所有项目都愿意开启 LTO。

而结合本文提出的技术来看，这一决定带来了巨大的收益：我们可以自由修改非内联函数的实现，而完全不会波及下游使用者。

### 将编译器与构建系统融为一体的可能性

C++20 Modules 解决的是单次构建中不同文件间的重复编译问题。

Rebuild Query 机制解决的是在一致缓存下，多次构建之间不必要的重复编译问题。

然而，在构建过程中依然存在大量重复计算。例如 `std::vector` 会被反复解析；即使用了 Modules，`std::vector` 依然会在各个 TU 中被反复反序列化。

我们曾设想过把编译器做成构建系统（或者反过来，将编译器深度集成进构建系统），从而消除更多重复计算。

比如，如果将查询和编译合并到同一个常驻进程中，前文提到的查询启动与 BMI 重复加载开销就可能自然消失。

此外还有许多其他可消除的冗余，例如重复的模板实例化以及重复的编译器优化。

### 为什么不干脆全权交给编译器处理？

最初我们也曾考虑过让编译器包揽一切的方案：编译器读取输入，如果发现已有对应的输出文件和 TUSnapshot，就自行比对输入与快照，认为没变化时直接提前退出。

这个方案听起来非常优雅——无需改动任何构建系统，开箱即用。但深入分析后，我们发现了几个难以回避的问题：

1. Bazel 会把每次构建动作放入沙箱（Sandbox）中，编译器根本看不到上一次构建的产物。
2. 编译器将不得不自行追踪所有依赖与状态，复杂度极高。目前构建系统天然管理着工具链、源文件、头文件和编译选项，如果交给编译器，编译器就得把自己变成一个微型构建系统来管理所有这些状态。
3. 如果编译器修改了产物文件的 `mtime`，基于 `mtime` 的构建系统可能会行为错乱；而如果不修改 `mtime`，下游产物的 `mtime` 就会早于上游文件，构建系统会判定产物过期并触发全量重建。归根结底，构建系统依然需要适配这种新的编译模型。
4. 在沙箱化构建中，一次编译往往会产生多个输出（包括用于重放告警的诊断信息等）。如果编译器提前返回而 Bazel 未作改造，原先保存的告警信息就会丢失，其他辅助输出也会遇到类似问题。

因此我们的结论是：让编译器独自处理一切在技术上或许能做成小型 POC，但在真实的复杂工程应用中，构建系统必须对这一模型有显式的认知与支持。

## 总结与未来工作

我们认为目前的实验结果相当不错，而且由于该方案已经在大型真实项目的数百个连续 Commit 上稳定运行，已经具备了一定程度的工程稳定性。

我们非常希望将这项工作贡献回上游社区。但与许多其他 Modules 特性一样，如果没有构建系统的配套支持，终端用户无法真正用上它。因此，我们目前正在积极寻求构建系统维护者（特别是 Bazel 维护者，因为我们已经具备一套 Bazel 实现）的支持。如果有足够多的构建系统与用户支持这一方向，并有更多人对此感兴趣，我们就可以推进将其合入上游的工作。
