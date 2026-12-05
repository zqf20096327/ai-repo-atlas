# h5i-dev/NoCompiler

⭐ 124 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/h5i-dev/NoCompiler) · [官网](https://nocompiler.dev) · 个人维护

**为人类/编译器/AI 生成的机器码提供 Lean 4 形式化验证的类型化汇编框架**

面向 RV64 与 AArch64 机器码的形式化验证框架：用带函数签名、内存权限与循环不变式的类型化汇编，静态验证内存安全与转换前后功能等价，检查器的可靠性在 Lean 4 中证明，从而最小化可信计算基。提供 nocompiler CLI，可从 Rust 与 C/C++ 生成带标注的 RV64 汇编，并附带反汇编与结构分析工具包；基准部分评估 musl 机器码的内存安全验证与 AI 驱动的超越 -O3 的改写。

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

- 类型化汇编：函数签名、内存权限、循环不变式
- 检查器 soundness 在 Lean 4 中证明，最小化 TCB
- 从 Rust/C-C++ 自动生成带类型标注的 RV64 汇编
- 二进制分析工具包：反汇编、反编译、结构分析

## 适用场景

- 验证编译器或 AI 生成的机器码是否内存安全
- 证明机器码优化改写与原指令功能等价
- 对二进制做反汇编与结构分析

## 场景标签

 · 领域:系统软件/编译器与程序验证

## 证据(README 行号)

> L3: NoCompiler is a typed assembly framework for formally verifying memory safety and functional equivalence at the mach
> L7: - **Can we go beyond compilers?** AI agents can optimize machine code beyond conventional compiler passes. Formal ve
> L82: **Machine-Code Equivalence & AI-Driven Optimization:** AI agents can optimize machine code beyond `-O3`, cutting es

## 星数曲线

```mermaid
xychart-beta
    title "h5i-dev/NoCompiler 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 112 --> 125
    line [113, 124]
```

2026-12-04 113 → 2026-12-05 124（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `d6d7b4a97c75` · [字段定义](../../DATASET.md)*
