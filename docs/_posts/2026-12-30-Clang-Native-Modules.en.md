---
layout: post
title: "Converting Clang to C++20 Native Modules: An Experiment Report"
date: 2026-12-30 +0800
categories: C++
toc: true
---

* TOC
{:toc}

Out of curiosity, I converted the Clang project into C++20 Modules natively (assisted by AI). Here is the experiment report.

The outcome lives in [clang-native-modules](https://github.com/ChuanqiXu9/llvm-project/tree/clang-native-modules).

Almost all headers, except headers providing necessary macros, are converted into module interfaces.

For example, [Sema.cppm](https://github.com/ChuanqiXu9/llvm-project/blob/clang-native-modules/clang/include/clang/Sema/Sema.cppm):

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

All the third-party libraries (LLVM) are wrapped by module interfaces, e.g., [llvm.core](https://github.com/ChuanqiXu9/llvm-project/blob/clang-native-modules/clang/modules/llvm/llvm.core.raw.cppm).

The converted version passed all lit tests.

Only one surprising point to me is that the rewriting process was much quicker than I imagined. I thought it might struggle for hours, but it made it within an hour. Maybe the pattern of header-to-module rewriting is too easy.

## Test Setup

Following are some data results. **Note that the baseline is already optimized by PCH.**

The test setup is:
- Based on the same commit `3ef5cca2df4b`.
- Same compiler: Clang 24 (built from source) with `libc++` and `lld`.
- `Release` enabled with `LLVM_ENABLE_ASSERTIONS=ON`.
- To be fair, the baseline has `CMAKE_CXX_SCAN_FOR_MODULES=OFF`.
- Test machine: 96 cores.

## Fresh Build (`-j 96`)

| Metric | Headers with PCH | Native modules (including `std` and `llvm.*` wrapper modules) | Comparison |
|---|---:|---:|---:|
| Total CPU time (User + Sys) | 5,819 s | 3,453.10 s | 41.6% reduction (1.71× CPU speedup) |
| Wall time (`-j 96`) | 1m 52.82 s (112.82 s) | 2m 02.30 s (122.30 s) | +9.5 s |
| Average concurrency | 52.4 cores | 28.2 cores | Limited by BMI serial depth under `-j 96` |
| Total time for all 944 `.cpp` compilations | 5,877.9 s | 3,017.9 s | 48.7% reduction (1.95× speedup) |
| Hotspot: `SemaOpenMP.cpp` | 63.58 s | 41.98 s | 1.51× speedup |
| Hotspot: `SemaExpr.cpp` | 60.57 s | 38.25 s | 1.58× speedup |

We can find that C++20 named modules can save 41.6% of total CPU time compared with headers. The major reason why Wall time is slower is that the structure of C++20 Named modules limits concurrency.

BTW, there is a CMake issue. If it is solved, it can improve the performance further: [cmake/cmake#27048](https://gitlab.kitware.com/cmake/cmake/-/work_items/27048).

## Incremental Builds

The major advantage of C++20 named modules compared with PCH is incremental builds. Following are some example scenarios (including linking time):

| Scenario | Headers wall | Headers CPU | Header steps | Modules wall | Modules CPU | Module steps | Wall speedup | CPU speedup |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1. Small leaf `.cpp` (`SemaOpenACCClauseAppertainment.cpp`) | 12.78 s | 12.8 s | 4 | 4.11 s | 6.4 s | 7 | 3.11× | 2.00× |
| 2. Hot leaf `.cpp` (`SemaDecl.cpp`) | 35.21 s | 34.9 s | 4 | 19.82 s | 21.9 s | 7 | 1.78× | 1.59× |
| 3. CodeGen leaf `.cpp` (`CGExprScalar.cpp`) | 17.44 s | 17.4 s | 4 | 7.77 s | 10.0 s | 7 | 2.25× | 1.74× |
| 4. Internal header (`CodeGenFunction.{h,cppm}`) | 55.94 s | 467.2 s | 110 | 26.92 s | 295.7 s | 103 | 2.08× | 1.58× |
| 5. Mid-level public interface added declaration (`CompilerInvocation.{h,cppm}`) | 36.80 s | 323.5 s | 55 | 22.92 s | 169.4 s | 79 | 1.61× | 1.91× |
| 6. Lowest-level core public interface (`Basic/SourceLocation.{h,cppm}`) | 96.29 s | 5,503.9 s | 898 | 79.79 s | 3,113.6 s | 1,451 | 1.21× | 1.77× |

## Fresh Build (`-j 16`)

As the above data shows, C++20 Named modules didn't use a lot of cores. So we conducted an experiment with `-j16`, which may resemble the case of most laptops.

| Scheme | Wall time (`-j16`) | Total CPU time (User + Sys) | Average core utilization | Comparison (modules vs. PCH) |
|---|---:|---:|---:|---:|
| **Headers + PCH** (default) | 4m 16.74 s (256.74 s) | 3,716.38 s (3,587.3 s user + 129.1 s system) | 14.47 / 16 cores | 1.00× |
| **Native modules** (no PCH; including `std` and `llvm.*`) | **3m 10.03 s (190.03 s)** | **2,568.71 s** (2,399.7 s user + 169.0 s system) | 13.51 / 16 cores | **Wall: 1.35× (26.0% less, 66.7 s faster)**<br>**CPU: 1.45× (30.9% less)** |

The result is pretty interesting to me.

## Why Not Push Upstream Directly?

The major reasons I didn't want to push this upstream directly are:

- C++20 modules need much newer toolchains, which seems to violate LLVM's policy, as LLVM wishes to be compiled by reasonably old toolchains.
- Clang/LLVM needs to be compiled by GCC/MSVC. While I can guarantee that the modularized Clang can be compiled by Clang, I don't have interest in supporting GCC/MSVC builds. If anyone is interested, this may be a good chance.
