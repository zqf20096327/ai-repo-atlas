# NeverSight/NeverD

⭐ 589 · C++ · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/NeverSight/NeverD) · 个人维护

**基于 LLVM 的二进制分析与反编译引擎，面向 AI 集成**

NeverD 是原生程序与智能合约的分析与反编译引擎，采用 1:1 指令级 lifting，语义手工编写以保持指令可观察行为。支持加载 PE/ELF/Mach-O/EVM/Solana SBF，输出 LLVM IR、C、Rust、Solidity 或重写后的二进制。通过纯 C API 的 libneverd 为 CLI、集成方与 agent 提供统一引擎，附带离线 SKILL.md 供 AI 助手使用；另提供可选的桌面工作台（Qt 布局、11 种 UI 语言）。许可证为 AGPL-3.0，README 注明项目处于 WIP 阶段。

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

- 1:1 指令级 lifting，未实现的指令抛出 UnliftedInstruction 而非跳过
- CLI/集成方/agent 共享 libneverd 纯 C API，输出 C、LLVM IR 与 JSON
- 支持 EVM 全部 150 个已分配操作码与 Solana SBF v0–v4
- 提供 AI 助手用的离线 SKILL.md 技能文件

## 适用场景

- 分析恶意软件样本并反编译为 C 或 LLVM IR
- 恢复 EVM 字节码对应的 Solidity 源码
- 通过 AI 助手按 SKILL.md 学习识别二进制格式与架构
- 修补并重写 PE/ELF/Mach-O 二进制

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The AI-friendly binary analysis & decompilation engine — 1:1 lift, built on LLVM**
> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p
> L114: **Using an AI assistant:** Paste the path printed after `AI skill:` into a prompt like this:

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 72 --> 637
    line [119, 145, 158, 173, 186, 192, 194, 202, 214, 241, 293, 297, 324, 360, 428, 472, 531, 559, 572, 574, 577, 580, 585, 590, 590]
```

2026-12-04 119 → 2027-01-02 590（+471）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `ea5d00edfec7` · [字段定义](../../DATASET.md)*
