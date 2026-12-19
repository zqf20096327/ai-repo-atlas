# Seahan1/hardware-agency-agents

⭐ 51 · PowerShell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Seahan1/hardware-agency-agents) · 个人维护 · 中文 README

**硬件工程师角色技能库：为 AI agent 提供 PCB/电源/EMC 等领域技能文档**

由 51 个硬件角色技能、8 个设计评审技能和 5 个专项技能构成的技能文档库，覆盖 PCB 实现、嵌入式硬件、电源、热与机械协同设计、EMC/合规、验证、SoC/FPGA 与通信接口等 10 个工程领域，全部提供中英双语版本。安装方式为 shell 脚本（macOS/Linux/Git Bash）或 PowerShell（Windows），可按角色与语言过滤安装，支持 Codex 与 Claude Code 两类 agent。数据表/BOM/原理图评审可直接基于用户提供的文件工作，另有 KiCad CLI、JLCEDA Pro MCP、LCSC MCP 三个可选工具集成。仓库声明其内容仅作讨论与评审参考，非官方内置库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 51 个角色技能 + 8 个设计评审技能 + 5 个专项技能，中英双语同步维护
- 专项技能可分析数据表、BOM、原理图、日志与示波器波形并溯源到证据
- 可选集成 KiCad CLI、JLCEDA Pro MCP、LCSC MCP 提取设计数据与器件目录信息
- 支持按 --lang/--role 过滤安装到 Codex 或 Claude Code

## 适用场景

- 给 AI agent 安装硬件角色技能辅助原理图与 PCB 约束评审
- 用 BOM Audit 技能核查装配表的重复、缺漏与数量错误
- 用示波器波形分析技能从 CSV 重新计算边沿时序与纹波
- 板卡发布前的 EVT/DVT 问题闭环与设计评审准备

## 场景标签

 · 领域:电子硬件工程/EDA

## 证据(README 行号)

> L14: `hardware-agency-agents` is an open-source library of hardware engineering skills. Choose a design or review role b
> L79: - 51 hardware role skills, 8 hardware design review skills and 5 specialized skills, all available in English and C
> L72: - This repository is a collection of hardware skill documents, not an official built-in library for any single agen

## 星数曲线

```mermaid
xychart-beta
    title "Seahan1/hardware-agency-agents 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 34 --> 52
    line [35, 36, 38, 39, 41, 42, 43, 44, 47, 48, 49, 51]
```

2026-11-20 35 → 2026-12-19 51（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e287807fff77` · [字段定义](../../DATASET.md)*
