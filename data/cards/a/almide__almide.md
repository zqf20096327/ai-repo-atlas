# almide/almide

⭐ 41 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/almide/almide) · [官网](https://almide.github.io/docs/) · 组织维护 · 中文 README

**为 LLM 编写与修改代码而设计的静态类型编程语言**

Almide 是一门静态类型编程语言，面向 AI agent 编写和修改代码的场景。一份源码可编译到 WebAssembly，或经 Rust 编译为原生二进制，两种构建在契约行为上输出相同字节。核心机制是编译期诊断：模型写错时，编译器在编写时指出错误并给出具体修复（如 E010 非穷尽 match 错误直接给出补全代码）。附带 almid e verify 校验、内置 test/fmt/check 工具链、Perceus 风格所有权推断（无 GC）。当前为 pre-1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 编译器错误信息携带位置、上下文与具体修复代码
- 一份源码编译到原生二进制与 WebAssembly，输出字节一致
- Perceus 风格所有权推断，无 GC、无生命周期标注
- 内置 test/fmt/check 工具与 SHA-256/Sigstore 发布校验

## 适用场景

- 让 AI agent 编写和修改代码，并在编写时捕获类型与分支遗漏错误
- 同一程序需要原生二进制与 WebAssembly 两种部署目标
- 需要无 GC 内存安全且无生命周期标注的语言环境

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L21: Almide is a statically typed programming language for code that AI agents write and edit. One source compiles direc
> L85: - **Diagnostics that name the fix** — every error carries its location and its context, and a concrete repair where

## 星数曲线

```mermaid
xychart-beta
    title "almide/almide 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-20", "2026-12-24"]
    y-axis "stars" 35 --> 42
    line [36, 39, 41, 41]
```

2026-11-25 36 → 2026-12-24 41（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c28c6f0df68e` · [字段定义](../../DATASET.md)*
