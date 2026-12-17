# nocompiler-dev/NoCompiler

⭐ 183 · Lean · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/nocompiler-dev/NoCompiler) · [官网](https://nocompiler.dev) · 个人维护

**为开发者提供机器码层的 Lean 4 形式化验证与类型化汇编框架**

NoCompiler 是一个带 Lean 4 可靠性证明的类型化汇编框架，用于在机器码层验证内存安全与功能等价：汇编带函数签名、内存权限与循环不变式，checker 的可靠性在 Lean 4 中针对形式化机器语义给出证明。提供 CLI（compile/safe check/safe prove/equiv prove/analyze），可从 Rust 与 C/C++ 生成类型化 RV64 汇编，并支持 ELF/PE/Mach-O 反汇编与反编译分析；代码来源可为人工、编译器或 AI agent。支持 RV64、AArch64、Thumb-2 三种架构，Thumb-2 的等价验证为部分完成。安装依赖 clang 或指定 nightly Rust 工具链，AI 驱动的二进制优化以基准数据与论文形式呈现。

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

- 类型化汇编含函数签名、内存权限与循环不变式
- checker 可靠性证明基于 Lean 4 形式化机器语义
- 从 Rust 和 C/C++ 自动生成类型化 RV64 汇编
- 支持 ELF/PE/Mach-O 的反汇编、反编译与结构分析

## 适用场景

- 验证编译器生成机器码的内存安全性
- 对二进制改写（含 AI 生成优化）做等价性证明
- 对发布二进制做反汇编与结构分析
- 在 Lean 4 中直接书写机器码层面的安全与等价定理

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: NoCompiler is a typed assembly framework for formally verifying memory safety and functional equivalence at the mach
> L16: - **Typed assembly:** Assembly with function signatures, memory permissions, and loop invariants.
> L17: - **Formally verified checker:** Soundness proved in Lean 4 against formal machine semantics.

## 星数曲线

```mermaid
xychart-beta
    title "nocompiler-dev/NoCompiler 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 173 --> 184
    line [174, 175, 182, 183]
```

2026-12-12 174 → 2026-12-17 183（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `00c50601c72b` · [字段定义](../../DATASET.md)*
