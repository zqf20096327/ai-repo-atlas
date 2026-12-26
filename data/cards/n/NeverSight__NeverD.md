# NeverSight/NeverD

⭐ 572 · C++ · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/NeverSight/NeverD) · 个人维护 · 中文 README

**基于 LLVM 的二进制分析与反编译引擎，面向 AI 与集成方**

NeverD 是一个原生程序与智能合约的分析、反编译引擎，核心机制是 1:1 指令级提升：指令语义手工编写，未覆盖指令在严格模式下抛出 UnliftedInstruction 而非猜测。加载 PE/ELF/Mach-O/EVM/SBF，输出 LLVM IR、C、Solidity、Rust 或重写后的二进制；CLI、集成方与 agent 共享同一引擎 libneverd 的纯 C API，另提供 C 与 Python SDK、可选桌面工作台及 Unicorn/KVM 等受限客户机执行。标注 [WIP]，需从源码构建，首次构建需编译 LLVM fork（约 30-60 分钟）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1:1 指令级提升，严格模式下未实现指令直接报错而非跳过
- 一条流水线多个出口：lift→LLVM IR、decompile→C/Solidity/Rust、patch→重写二进制
- CLI、集成方与 agent 共享 libneverd 纯 C API，输出结构化 C/LLVM IR/JSON
- 支持 PE/ELF/Mach-O/EVM/SBF，覆盖 x86-64/i386/AArch64/ARM32 及多个实验性架构

## 适用场景

- 对原生二进制与智能合约做反编译与源码级恢复
- 通过 C/Python SDK 将二进制分析集成到 agent 工作流
- 对 ELF/PE/Mach-O 做机器码重写与补丁
- 分析恶意软件与安全研究场景的逆向工作

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The AI-friendly binary analysis & decompilation engine — 1:1 lift, built on LLVM**
> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p
> L89: **Requirements:** CMake ≥ 3.20 · Ninja · a C++20 compiler · Git submodules (including the LLVM fork and Capstone)

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 70 --> 617
    line [115, 116, 117, 119, 145, 158, 173, 186, 192, 194, 202, 214, 241, 293, 297, 324, 360, 428, 472, 531, 559, 572]
```

2026-11-27 115 → 2026-12-26 572（+457）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `2f5452b663ce` · [字段定义](../../DATASET.md)*
