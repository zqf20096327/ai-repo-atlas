# h5i-dev/NoCompiler

⭐ 174 · Lean · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/h5i-dev/NoCompiler) · [官网](https://nocompiler.dev) · 个人维护

**面向开发者的机器码类型化汇编框架，在 Lean 4 中形式化验证内存安全与等价性**

NoCompiler 提供带函数签名、内存权限与循环不变式的类型化汇编，其检查器的可靠性在 Lean 4 中给出证明。支持从 Rust 与 C/C++ 函数生成类型化 RV64/AArch64/Thumb-2 汇编，验证内存安全与变换前后的功能等价，并附反汇编、反编译与结构分析的二进制工具链。基准测试涵盖 musl libc 编译产物验证及 AI 代理生成的机器码优化证明。通过 cargo、安装脚本或源码构建分发，Apache 2.0 许可。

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

- 类型化汇编携带函数签名、内存权限与循环不变式
- 检查器可靠性在 Lean 4 中形式化证明，最小化可信计算基
- 支持 RISC-V RV64、AArch64、Thumb-2 三种架构
- 提供 nocompiler analyze 反汇编/反编译 ELF、PE、Mach-O 二进制

## 适用场景

- 对 C/C++/Rust 编译出的机器码验证内存安全
- 在 Lean 4 中书写并证明两段机器码的功能等价
- 对 AI 代理生成的机器码优化做等价性形式化证明
- 对现有二进制进行反汇编与结构分析

## 场景标签

 · 领域:编译器与形式化验证

## 证据(README 行号)

> L3: NoCompiler is a typed assembly framework for formally verifying memory safety and functional equivalence at the mach
> L10: 	- AI agents can discover machine-code optimizations that conventional compilers miss.
> L99: **Machine-Code Equivalence & AI-Driven Optimization:** AI agents can optimize machine code beyond `-O3`, cutting es

## 星数曲线

```mermaid
xychart-beta
    title "h5i-dev/NoCompiler 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 107 --> 180
    line [113, 124, 132, 134, 137, 174, 174]
```

2026-12-04 113 → 2026-12-11 174（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `73bd9f4215e7` · [字段定义](../../DATASET.md)*
