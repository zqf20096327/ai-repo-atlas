# h5i-dev/NoCompiler

⭐ 134 · Lean · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/h5i-dev/NoCompiler) · [官网](https://nocompiler.dev) · 个人维护

**面向机器码的形式验证汇编框架，供系统/嵌入式开发者使用**

基于类型化汇编与 Lean 4 证明的机器码验证框架：检查器以形式机器语义为基础，验证内存安全（算术约束与内存能力）与代码变换的功能等价（类型不变式与关系推理）。支持从 Rust 与 C/C++ 函数生成带类型标注的 RV64 汇编，覆盖 RISC-V RV64 与 AArch64，并提供反汇编、反编译与结构化分析的二进制分析工具。通过 nocompiler CLI 使用，提供安装脚本、Cargo 与源码构建三种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检查器健全性在 Lean 4 中证明，缩小可信计算基（TCB）
- 从 Rust/C-C++ 函数自动生成带类型的 RV64 汇编
- 验证编译器或 AI agent 生成机器码的内存安全与功能等价
- 附带反汇编/反编译/结构分析的二进制分析工具集

## 适用场景

- 对编译器生成的机器码做内存安全形式验证
- 证明 AI agent 提出的机器码优化改写与原代码等价
- 对二进制文件进行反汇编与结构化分析

## 场景标签

 · 领域:系统软件/编译与程序验证

## 证据(README 行号)

> L3: NoCompiler is a typed assembly framework for formally verifying memory safety and functional equivalence at the mach
> L20: - **Verifiable compilation target:** Auto-generates typed RV64 assembly from supported Rust and C/C++ functions.
> L82: **Machine-Code Equivalence & AI-Driven Optimization:** AI agents can optimize machine code beyond `-O3`, cutting es

## 星数曲线

```mermaid
xychart-beta
    title "h5i-dev/NoCompiler 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 111 --> 136
    line [113, 124, 132, 134, 134]
```

2026-12-04 113 → 2026-12-08 134（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `dd8ae1ca47a8` · [字段定义](../../DATASET.md)*
