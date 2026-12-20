# Seahan1/hardware-agency-agents

⭐ 51 · PowerShell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Seahan1/hardware-agency-agents) · 个人维护 · 中文 README

**为 AI 代理提供硬件工程技能文档库，覆盖 PCB/嵌入式/电源/EMC**

以 Markdown 技能文档组织的硬件工程技能库：51 个角色技能、8 个设计评审技能、5 个专项技能，中英双语，按 10 个工程领域划分（PCB、嵌入式硬件、电源、热/机械协同、EMC 合规、验证、SoC/FPGA、通信接口）。通过 curl 脚本或 PowerShell 安装器把 SKILL.md 装入 Codex 或 Claude Code 的技能目录。专项技能接受数据手册、BOM、原理图、日志、波形 CSV 等输入并给出带溯源的分析；文档强调结论需用户对照数据手册与实测验证，非项目正确性保证。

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

- 51 个角色技能 + 8 个设计评审技能 + 5 个专项技能，全部中英双语
- 专项技能覆盖数据手册对比、BOM 审计、原理图评审、日志分析、波形分析
- 可接 KiCad CLI、JLCEDA Pro MCP、LCSC MCP 提取设计数据与器件信息
- 提供 curl/PowerShell 安装器，支持按语言与角色筛选安装

## 适用场景

- STM32 控制板原理图评审时让 AI 代理按角色给出评审意见
- 用 BOM Audit 技能核对装配表的位号重复与缺料问题
- 板卡放行前做 EVT/DVT 阶段的硬件设计评审
- 示波器波形 CSV 让代理重算边沿时序与过冲

## 场景标签

 · 领域:电子硬件工程/EDA

## 证据(README 行号)

> L14: `hardware-agency-agents` is an open-source library of hardware engineering skills. Choose a design or review role b
> L76: - This repository is a collection of hardware skill documents, not an official built-in library for any single agen
> L83: - 51 hardware role skills, 8 hardware design review skills and 5 specialized skills, all available in English and C

## 星数曲线

```mermaid
xychart-beta
    title "Seahan1/hardware-agency-agents 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 34 --> 52
    line [35, 36, 38, 39, 41, 42, 43, 44, 47, 48, 49, 51, 51]
```

2026-11-21 35 → 2026-12-20 51（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b21bf0eb00b8` · [字段定义](../../DATASET.md)*
