# NeverSight/NeverD

⭐ 585 · C++ · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/NeverSight/NeverD) · 个人维护 · 中文 README

**给逆向/安全分析者的多格式二进制反编译引擎，输出可供 AI 助手使用的技能文件**

基于 LLVM 的本地与智能合约分析与反编译引擎，采用手工语义的 1:1 指令级提升：加载 PE/ELF/Mach-O、EVM 字节码与 Solana SBF 程序，产出 LLVM IR、C、Rust（SBF）、Solidity（EVM）或重写后的二进制。CLI、集成方与 agent 通过纯 C API 共享同一引擎 libneverd，输出结构化 C、LLVM IR 与 JSON。默认严格模式，未实现提升的指令直接抛错而不静默跳过。提供独立 CLI 安装脚本、源码构建、可选桌面工作台，并附带 SKILL.md 供 AI 助手读取。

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

- 1:1 指令级提升，严格模式未覆盖指令抛 UnliftedInstruction 而非跳过
- 支持 PE/ELF/Mach-O、EVM、SBF，输出 LLVM IR/C/Rust/Solidity 或重写二进制
- 通过 libneverd 纯 C API 与 C + Python SDK 对外提供同一引擎
- 安装包附带 SKILL.md，供 AI 助手读取以学习 CLI 用法

## 适用场景

- 把原生二进制或智能合约字节码反编译为 C/Rust/Solidity 源码
- 对恶意软件做格式与架构识别等安全分析
- 通过 patch 命令重写二进制机器码
- 把 SKILL.md 喂给 AI 助手让其代为操作二进制分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The AI-friendly binary analysis & decompilation engine — 1:1 lift, built on LLVM**
> L28: NeverD is a native and smart-contract analysis and decompilation engine built on **1:1 instruction-level lifting**:
> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p
> L107: **Using an AI assistant:** Paste the path printed after `AI skill:` into a prompt like this:
> L149: The optional desktop workbench follows the classic interactive-disassembler layout and shortcuts, with disassembly

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 71 --> 631
    line [117, 119, 145, 158, 173, 186, 192, 194, 202, 214, 241, 293, 297, 324, 360, 428, 472, 531, 559, 572, 574, 577, 580, 585]
```

2026-12-02 117 → 2026-12-31 585（+468）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c883557f2c15` · [字段定义](../../DATASET.md)*
