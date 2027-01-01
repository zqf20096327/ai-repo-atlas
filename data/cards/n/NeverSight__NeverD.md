# NeverSight/NeverD

⭐ 590 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/NeverSight/NeverD) · 个人维护 · 中文 README

**给安全研究员和 AI 代理的 LLVM 级二进制分析与反编译引擎**

NeverD 是构建于 LLVM 之上的二进制分析与反编译引擎，读取 PE/ELF/Mach-O、EVM 字节码与 Solana SBF 程序，经 lift→decompile→patch 管线输出 LLVM IR、C、Rust、Solidity 或重写后的二进制；未覆盖指令默认抛错而非猜测。CLI、集成方与 agent 共用 libneverd 引擎的纯 C API，附 C 与 Python SDK，安装器提供 SKILL.md 供 AI 助手按提示词加载使用。仓库标注 WIP，许可证 AGPL-3.0，并在可接受使用条款中限制用于破坏客户端保护。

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

- 1:1 指令级提升，strict 模式下未覆盖指令抛 UnliftedInstruction
- 单一管线多出口：LLVM IR / C / Solidity / Rust / 重写二进制
- libneverd 纯 C API 与结构化 JSON 输出，供 CLI、集成方与 agent 共用
- 安装器附带 SKILL.md，供 AI 助手读取后演示 CLI 用法

## 适用场景

- 把 ELF/PE/Mach-O 二进制提升为 LLVM IR 或反编译为 C
- 分析 EVM 智能合约字节码并生成 Solidity
- 在 agent 工作流中通过 C API 批量分析二进制
- 安全研究中分析恶意软件与客户端程序（遵守使用条款）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The AI-friendly binary analysis & decompilation engine — 1:1 lift, built on LLVM**
> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 72 --> 637
    line [119, 145, 158, 173, 186, 192, 194, 202, 214, 241, 293, 297, 324, 360, 428, 472, 531, 559, 572, 574, 577, 580, 585, 590]
```

2026-12-03 119 → 2027-01-01 590（+471）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `54c5a9b2e6e6` · [字段定义](../../DATASET.md)*
