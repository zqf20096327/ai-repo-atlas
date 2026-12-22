# NeverSight/NeverD

⭐ 428 · C++ · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/NeverSight/NeverD) · 个人维护 · 中文 README

**面向 AI/集成方的二进制分析与反编译引擎，基于 LLVM**

NeverD 是一个原生程序与智能合约的分析与反编译引擎，核心是 1:1 指令级 lifting：每条支持指令的语义手工编写并保留可观察行为。它读取 PE/ELF/Mach-O/EVM 字节码/Solana SBF，产出 LLVM IR、C、Rust（SBF）、Solidity（EVM）或重写后的二进制。引擎 libneverd 通过纯 C API 供 CLI、集成方与 agent 共用，输出结构化 C/LLVM IR/JSON；默认严格模式，未命中的指令抛出 UnliftedInstruction 而不跳过。另含可选桌面工作台、Python 插件与签名库。许可证为 AGPL-3.0，需从源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1:1 指令级 lifting，默认严格模式拒绝猜测未支持指令
- lift→LLVM IR、decompile→C/Solidity/Rust、patch→二进制重写的统一管线
- libneverd 纯 C API 与 JSON 输出，面向 agent 与集成方
- 支持 MIPS/RISC-V/PowerPC（部分实验性）与 Android/iOS 移动目标

## 适用场景

- 将原生二进制或 EVM/SBF 合约反编译为 C/Rust/Solidity 源码
- 通过 CLI 或 C API 在 agent 工作流中做二进制分析与补丁
- 恶意软件分析与安全研究中的反汇编、CFG 恢复与交叉引用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The AI-friendly binary analysis & decompilation engine — 1:1 lift, built on LLVM**
> L28: NeverD is a native and smart-contract analysis and decompilation engine built on **1:1 instruction-level lifting**:
> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 81 --> 459
    line [112, 115, 116, 117, 119, 145, 158, 173, 186, 192, 194, 202, 214, 241, 293, 297, 324, 360, 428]
```

2026-11-23 112 → 2026-12-22 428（+316）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `7b83f83a0e34` · [字段定义](../../DATASET.md)*
