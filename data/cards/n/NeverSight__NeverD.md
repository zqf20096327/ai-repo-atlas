# NeverSight/NeverD

⭐ 472 · C++ · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/NeverSight/NeverD) · 组织维护 · 中文 README

**基于 LLVM 的二进制分析与反编译引擎，供逆向工程师与 AI agent 调用**

NeverD 是一个原生程序与智能合约的分析、反编译引擎，核心机制为 1:1 指令级语义提升：每条指令的语义手工编写，未覆盖指令在严格模式下直接抛错而非跳过。支持 PE/ELF/Mach-O/EVM/SBF 输入，输出 LLVM IR、C、Solidity、Rust 或重写后的二进制；通过统一 C API（libneverd）同时服务 CLI、集成方与 agent。首次构建需本地编译 LLVM fork，耗时约 30–60 分钟；另有可选的 Qt 桌面工作台，处于待验证状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 1:1 指令级语义提升，严格模式下未提升指令抛 UnliftedInstruction 而非跳过
- 单一流水线多出口：lift→LLVM IR、decompile→C/Solidity/Rust、patch→重写二进制
- 纯 C API（libneverd）供 CLI、集成方与 agent 共用，输出结构化 JSON
- 支持 EVM 全部 150 个操作码及 Solana SBF v0–v4

## 适用场景

- 把 PE/ELF/Mach-O 二进制反编译为可读的 C 伪代码或 LLVM IR
- 分析 EVM 字节码并生成 Solidity 源码
- 通过 patch 命令重写二进制中的机器码
- 在 agent 工作流中通过 C API 或 CLI 集成二进制分析

## 场景标签

`网络安全` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L28: NeverD is a native and smart-contract analysis and decompilation engine built on **1:1 instruction-level lifting**:
> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 76 --> 508
    line [112, 115, 116, 117, 119, 145, 158, 173, 186, 192, 194, 202, 214, 241, 293, 297, 324, 360, 428, 472]
```

2026-11-24 112 → 2026-12-23 472（+360）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9ca05ebfe239` · [字段定义](../../DATASET.md)*
