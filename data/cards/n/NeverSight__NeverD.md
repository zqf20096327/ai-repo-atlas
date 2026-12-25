# NeverSight/NeverD

⭐ 559 · C++ · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/NeverSight/NeverD) · 组织维护

**基于 LLVM 的二进制分析与反编译引擎，面向 AI 集成**

NeverD 是构建于 LLVM 之上的原生程序与智能合约分析反编译引擎，采用手工编写的语义实现 1:1 指令级提升。加载 PE/ELF/Mach-O、EVM 字节码与 Solana SBF 程序，输出 LLVM IR、C、Solidity、Rust 或重写后的二进制。CLI、集成方与 agent 通过纯 C API 共享 libneverd 引擎；默认严格模式，未实现提升的指令抛出异常而不跳过。首次构建需本地编译 LLVM fork（30–60 分钟），项目标注 WIP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 1:1 指令级提升，严格模式下未提升指令抛出 UnliftedInstruction
- 统一管线多出口：lift→LLVM IR、decompile→C/Solidity/Rust、patch→重写二进制
- CLI/集成方/agent 共享 libneverd，纯 C API 与结构化 JSON 输出
- 支持 EVM 全部 150 个操作码与 Solana SBF v0–v4

## 适用场景

- 将原生二进制或智能合约提升为 LLVM IR / C / Rust 供进一步分析
- 分析恶意软件样本并生成可读伪代码
- 通过 C/Python SDK 把反编译能力集成进自动化工具链

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The AI-friendly binary analysis & decompilation engine — 1:1 lift, built on LLVM**
> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p
> L34: - **Guest execution** — bounded processes, Android native libraries and x64 Windows drivers run on Unicorn (x64/ARM

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 68 --> 603
    line [112, 115, 116, 117, 119, 145, 158, 173, 186, 192, 194, 202, 214, 241, 293, 297, 324, 360, 428, 472, 531, 559]
```

2026-11-26 112 → 2026-12-25 559（+447）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `a7905a3c1948` · [字段定义](../../DATASET.md)*
