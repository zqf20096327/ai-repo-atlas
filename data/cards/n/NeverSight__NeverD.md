# NeverSight/NeverD

⭐ 577 · C++ · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/NeverSight/NeverD) · 个人维护

**给逆向工程师的 AI 友好二进制分析与反编译引擎**

基于 LLVM 的 1:1 指令级提升引擎：加载 PE/ELF/Mach-O、EVM 字节码与 Solana SBF 程序，产出 LLVM IR、C、Rust（SBF）、Solidity（EVM）或重写后的二进制；语义由手工编写，未命中提升器的指令默认抛错而非跳过。CLI、集成方与 agent 共享同一引擎库 libneverd，通过纯 C API 与结构化 JSON 输出交互；安装包附带 SKILL.md 技能文件供 AI 助手读取。支持源码构建与脚本安装的独立 CLI，另有可选的桌面工作台（标注 WIP）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 1:1 指令级提升，严格模式默认开启，未提升指令抛 UnliftedInstruction
- 支持 PE/ELF/Mach-O、EVM 150 个操作码、Solana SBF 等多目标
- CLI 与 agent 通过纯 C API 共享 libneverd，输出结构化 C/LLVM IR/JSON
- 安装包附带 SKILL.md 离线技能文件供 AI 助手使用

## 适用场景

- 将本地二进制反编译为 C 或 LLVM IR 做安全分析
- 分析 EVM/Solana 智能合约字节码并还原源码
- 在 AI 助手中调用 neverd CLI 完成二进制格式与架构识别
- 重写（patch）PE/ELF/Mach-O 机器码

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The AI-friendly binary analysis & decompilation engine — 1:1 lift, built on LLVM**
> L32: - **Built for AI and integrators** — the CLI, integrators and agents share one engine, **`libneverd`**, through a p
> L107: **Using an AI assistant:** Paste the path printed after `AI skill:` into a prompt like this:

## 星数曲线

```mermaid
xychart-beta
    title "NeverSight/NeverD 星数(近 23 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 71 --> 623
    line [117, 119, 145, 158, 173, 186, 192, 194, 202, 214, 241, 293, 297, 324, 360, 428, 472, 531, 559, 572, 574, 577, 577]
```

2026-11-30 117 → 2026-12-29 577（+460）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `fda85c7af4a9` · [字段定义](../../DATASET.md)*
