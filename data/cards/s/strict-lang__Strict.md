# strict-lang/Strict

⭐ 15 · LLVM · MIT · 推送 2026-12-27 · [GitHub](https://github.com/strict-lang/Strict) · [官网](https://strict-lang.org) · 组织维护

**面向人类与 AI 可读写的自举编程语言**

Strict 是一门可自举的编程语言：编译器能编译自身，VM 运行嵌入在方法中的测试，原生编译器基于 MLIR 和 LLVM 构建。语言设计目标是人与 AI 都能读写和修改代码。支持跨 CPU 核心或 GPU 运行循环，面向桌面、移动与 Web 应用。标准库提供 Number、Text、List、Dictionary、File、Error 等基础类型，包覆盖数学、图像、神经网络、机器学习、JSON、网络等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自举编译器，VM 运行方法内嵌测试，原生编译器基于 MLIR/LLVM
- 循环可跨 CPU 核心或 GPU 运行，目标平台覆盖桌面/移动/Web
- 设计目标为人类与 AI 均可读、改、写代码
- 标准库含神经网络与机器学习等包

## 适用场景

- 希望 AI 直接读写和修改代码库的开发场景
- 开发桌面、移动或 Web 应用程序
- 编写带有内嵌测试验证的语言代码

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L1: # Strict
> L3: Strict compiles itself. The VM runs tests embedded in methods. The native compiler uses MLIR and LLVM.
> L4: Strict can run loops across CPU cores or on a GPU. It targets desktop, mobile and web applications.

## 星数曲线

```mermaid
xychart-beta
    title "strict-lang/Strict 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `3a8f8e7a41d5` · [字段定义](../../DATASET.md)*
