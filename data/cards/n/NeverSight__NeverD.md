# NeverSight/NeverD

⭐ 531 · C++ · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/NeverSight/NeverD) · 个人维护

**面向 AI/集成方的二进制分析与反编译引擎（LLVM 构建，WIP）**

NeverD 基于 1:1 指令级提升构建二进制与智能合约分析反编译引擎：手工编写语义，加载 PE/ELF/Mach-O/EVM 字节码/SBF 程序，输出 LLVM IR、C、Solidity（EVM）、Rust（SBF）或重写后的二进制。CLI、集成方与 agent 共享同一引擎 libneverd，通过纯 C API 提供确定性错误与结构化输出，另提供 C 与 Python SDK。strict 模式默认开启，无法提升的指令抛异常而非跳过；首次构建需本地编译 LLVM fork，耗时约 30-60 分钟；标注为 WIP 项目。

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

- 一条流水线多个出口：lift→LLVM IR、decompile→C/Solidity/Rust、patch→重写二进制
- libneverd 纯 C API 供 CLI、集成方与 agent 共享，结构化 C/LLVM IR/JSON 输出
- 支持多架构与实验性目标：x86-64/i386/AArch64/ARM32/MIPS/RISC-V/PowerPC/SPARC/Xtensa/EVM/SBF
- 可选桌面工作台：反汇编/图/伪代码/IR/hex 视图，11 种 UI 语言

## 适用场景

- 将 PE/ELF/Mach-O 二进制提升为 LLVM IR 或反编译为 C
- 反编译 EVM 合约为 Solidity、SBF 程序为 Rust
- 为 agent 或集成工具提供二进制分析能力的 C API/SDK
- 恶意软件与 Claude Code 等安全分析（限合规用途）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L28: NeverD is a native and smart-contract analysis and decompilation engine built on **1:1 instruction-level lifting**:
> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 71 --> 572
    line [112, 115, 116, 117, 119, 145, 158, 173, 186, 192, 194, 202, 214, 241, 293, 297, 324, 360, 428, 472, 531]
```

2026-11-25 112 → 2026-12-24 531（+419）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `a2fbdf829eda` · [字段定义](../../DATASET.md)*
