# nocompiler-dev/NoCompiler

⭐ 183 · Lean · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/nocompiler-dev/NoCompiler) · [官网](https://nocompiler.dev) · 个人维护

**Lean 4 类型化汇编框架：机器码内存安全与等价性形式化验证**

面向机器码层面的形式化验证框架：从 Rust/C/C++ 编译生成带函数签名、内存权限与循环不变量的类型化汇编，用 Lean 4 证明检查器的可靠性，验证内存安全与代码变换的功能等价。提供 CLI（compile/safe/equiv/analyze）与 Lean 4 库两种使用方式，支持 RV64、AArch64、Thumb-2 三个架构，并带 ELF/PE/Mach-O 反汇编分析工具。通过缩小可信基（TCB）降低对编译器的信任依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 类型化汇编：函数签名、内存权限与循环不变量标注
- 检查器可靠性在 Lean 4 中给出形式化证明
- 支持从 Rust 与 C/C++ 自动生成类型化 RV64/AArch64/Thumb-2 汇编
- 对编译产物做内存安全验证（musl/relibc 评测）与等价性证明

## 适用场景

- 对编译器生成的机器码验证内存安全性质
- 证明两个函数或二进制在机器码层面功能等价
- 对 AI agent 产出的机器码改写做形式化等价验证
- 对 ELF/PE/Mach-O 二进制做反汇编与结构分析

## 场景标签

 · 领域:系统软件/程序验证

## 证据(README 行号)

> L3: NoCompiler is a typed assembly framework for formally verifying memory safety and functional equivalence at the mach
> L10: 	- AI agents can discover machine-code optimizations that conventional compilers miss.
> L99: **Machine-Code Equivalence & AI-Driven Optimization:** AI agents can optimize machine code beyond `-O3`, cutting es

## 星数曲线

```mermaid
xychart-beta
    title "nocompiler-dev/NoCompiler 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 173 --> 184
    line [174, 175, 182, 183, 183]
```

2026-12-12 174 → 2026-12-18 183（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9735ce5688f0` · [字段定义](../../DATASET.md)*
