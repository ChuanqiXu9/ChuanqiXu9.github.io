---
layout: post
title: "将 Clang 原生迁移到 C++20 Modules：实验报告"
date: 2026-12-30 +0800
categories: C++
toc: true
---

*本文原文为[英文](./Clang-Native-Modules.en.html)，由 LLM 翻译为中文。如有表述不自然之处，欢迎联系指正。*

* TOC
{:toc}

出于好奇，我（借助 AI 的辅助）将 Clang 项目原生迁移到了 C++20 Modules。以下是本次实验的报告。

迁移结果位于 [clang-native-modules](https://github.com/ChuanqiXu9/llvm-project/tree/clang-native-modules) 分支。

除了提供必要宏定义的头文件之外，几乎所有头文件都被转换成了模块接口（module interfaces）。

例如，[Sema.cppm](https://github.com/ChuanqiXu9/llvm-project/blob/clang-native-modules/clang/include/clang/Sema/Sema.cppm)：

```C++
module;
#include "LLVMMacros.h"

export module clang:Sema.Sema;

export import std.compat;
export import llvm.core;
export import :APINotes.APINotesManager;
export import :AST.ASTFwd;
export import :AST.ASTLambda;
export import :AST.Attr;
...
export import :Sema.TypoCorrection;
export import :Sema.Weak;

//===--- Sema.h - Semantic Analysis & AST Building --------------*- C++ -*-===//
//
// Part of the LLVM Project, under the Apache License v2.0 with LLVM Exceptions.
// See https://llvm.org/LICENSE.txt for license information.
// SPDX-License-Identifier: Apache-2.0 WITH LLVM-exception
//
//===----------------------------------------------------------------------===//
//
// This file defines the Sema class, which performs semantic analysis and
// builds ASTs.
//
//===----------------------------------------------------------------------===//


extern "C++" namespace llvm {
struct InlineAsmIdentifierInfo;
} // namespace llvm

...
```

所有第三方库（即 LLVM）都通过模块接口进行了封装，例如 [llvm.core](https://github.com/ChuanqiXu9/llvm-project/blob/clang-native-modules/clang/modules/llvm/llvm.core.raw.cppm)。

转换后的版本通过了所有的 lit 测试。

唯一让我感到惊讶的一点是，整个重写过程比我想象中快得多。我原本以为可能要折腾好几个小时，但不到一个小时就搞定了。也许“头文件转模块”这种改写模式本身就足够简单。

## 测试环境

以下是一些测试数据。**请注意，作为对照的基线（baseline）版本已经启用了 PCH 优化。**

测试环境配置如下：
- 基于同一个 commit：`3ef5cca2df4b`。
- 使用相同的编译器：从源码构建的 Clang 24，搭配 `libc++` 和 `lld`。
- 开启 `Release` 构建，并启用 `LLVM_ENABLE_ASSERTIONS=ON`。
- 为了公平对比，基线版本关闭了模块扫描（`CMAKE_CXX_SCAN_FOR_MODULES=OFF`）。
- 测试机器：96 核。

## 全量构建（`-j 96`）

| 指标 | Headers + PCH | Native Modules（含 `std` 与 `llvm.*` 封装模块） | 对比 |
|---|---:|---:|---:|
| 总 CPU 时间（User + Sys） | 5,819 s | 3,453.10 s | 减少 41.6%（1.71× CPU 加速） |
| Wall 时间（`-j 96`） | 1m 52.82 s (112.82 s) | 2m 02.30 s (122.30 s) | +9.5 s |
| 平均并发度 | 52.4 核 | 28.2 核 | 在 `-j 96` 下受限于 BMI 串行依赖深度 |
| 全部 944 个 `.cpp` 编译总耗时 | 5,877.9 s | 3,017.9 s | 减少 48.7%（1.95× 加速） |
| 热点文件：`SemaOpenMP.cpp` | 63.58 s | 41.98 s | 1.51× 加速 |
| 热点文件：`SemaExpr.cpp` | 60.57 s | 38.25 s | 1.58× 加速 |

可以看到，与头文件方案相比，C++20 Named Modules 能够节省 41.6% 的总 CPU 时间。而 Wall 时间反而稍慢的主要原因在于，C++20 Named Modules 的依赖结构限制了更高的并发度。

顺带一提，目前有一个相关的 CMake Issue：[cmake/cmake#27048](https://gitlab.kitware.com/cmake/cmake/-/work_items/27048)。如果该问题得到解决，性能还可以进一步提升。

## 增量构建

与 PCH 相比，C++20 Named Modules 的主要优势在于增量构建。以下是若干典型增量修改场景的测试结果（包含链接时间）：

| 场景 | Headers Wall | Headers CPU | Header 步骤数 | Modules Wall | Modules CPU | Module 步骤数 | Wall 加速比 | CPU 加速比 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1. 小型叶子 `.cpp`（`SemaOpenACCClauseAppertainment.cpp`） | 12.78 s | 12.8 s | 4 | 4.11 s | 6.4 s | 7 | 3.11× | 2.00× |
| 2. 热点叶子 `.cpp`（`SemaDecl.cpp`） | 35.21 s | 34.9 s | 4 | 19.82 s | 21.9 s | 7 | 1.78× | 1.59× |
| 3. CodeGen 叶子 `.cpp`（`CGExprScalar.cpp`） | 17.44 s | 17.4 s | 4 | 7.77 s | 10.0 s | 7 | 2.25× | 1.74× |
| 4. 内部头文件（`CodeGenFunction.{h,cppm}`） | 55.94 s | 467.2 s | 110 | 26.92 s | 295.7 s | 103 | 2.08× | 1.58× |
| 5. 中层公共接口新增声明（`CompilerInvocation.{h,cppm}`） | 36.80 s | 323.5 s | 55 | 22.92 s | 169.4 s | 79 | 1.61× | 1.91× |
| 6. 最底层核心公共接口（`Basic/SourceLocation.{h,cppm}`） | 96.29 s | 5,503.9 s | 898 | 79.79 s | 3,113.6 s | 1,451 | 1.21× | 1.77× |

## 全量构建（`-j 16`）

此外，从上面的数据可以看出，C++20 Named Modules 并没有占用特别多的核心。因此我们还做了一组 `-j16` 的测试，以模拟大多数笔记本电脑的构建环境。

| 方案 | Wall 时间（`-j16`） | 总 CPU 时间（User + Sys） | 平均核心利用率 | 对比（Modules vs. PCH） |
|---|---:|---:|---:|---:|
| **Headers + PCH**（默认） | 4m 16.74 s (256.74 s) | 3,716.38 s（3,587.3 s user + 129.1 s system） | 14.47 / 16 核 | 1.00× |
| **Native Modules**（无 PCH；含 `std` 与 `llvm.*`） | **3m 10.03 s (190.03 s)** | **2,568.71 s**（2,399.7 s user + 169.0 s system） | 13.51 / 16 核 | **Wall: 1.35×（减少 26.0%，快 66.7 s）**<br>**CPU: 1.45×（减少 30.9%）** |

这个结果对我来说相当有意思。

## 为什么不直接推送到上游？

我不打算把这项改动直接推送到上游的主要原因有两点：

- C++20 Modules 需要非常新的工具链，这似乎违背了 LLVM 的策略——LLVM 希望能够使用相对较旧的工具链进行编译。
- Clang/LLVM 需要同时支持使用 GCC 和 MSVC 编译。虽然我可以保证模块化后的 Clang 能够用 Clang 正常编译，但我没有兴趣去维护 GCC 和 MSVC 的构建支持。如果有人对此感兴趣，这或许是个不错的机会。
