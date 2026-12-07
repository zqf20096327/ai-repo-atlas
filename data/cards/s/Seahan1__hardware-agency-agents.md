# Seahan1/hardware-agency-agents

⭐ 39 · PowerShell · MIT · 推送 2026-11-24 · [GitHub](https://github.com/Seahan1/hardware-agency-agents) · 个人维护 · 中文 README

**为 AI agent 提供硬件工程角色技能文档库（48+16 技能）**

按真实工程角色组织的硬件工程技能文档集，覆盖 PCB 实现、嵌入式硬件、电源、EMC/合规、验证、SoC/FPGA 平台与通信接口等 8 个领域，共 48 个角色技能加 16 个设计评审技能，中英文同步维护。每个技能文档描述角色边界、技术约束、工作流与交付物，用于为 Codex 或 Claude Code 等 agent 安装并作为工程角色模板，辅助原理图评审、约束分析、调试假设与验证计划。README 声明其非任何平台的官方内置库，结论仍需对照数据手册与标准验证。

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

- 48 个硬件角色技能加 16 个设计评审技能，中英双语
- 覆盖 8 个工程领域（PCB/嵌入式/电源/EMC/验证/平台/接口等）
- 提供 zsh/PowerShell 安装脚本，支持 Codex 与 Claude Code
- 按任务边界选择主技能并组合相邻支持技能的使用方法

## 适用场景

- 让 AI agent 以特定硬件工程师角色参与原理图评审
- STM32/Buck 电源等具体板级设计问题的约束与调试分析
- 板卡发布前或 EVT/DVT 阶段的设计评审与验证收口

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L14: `hardware-agency-agents` is an open-source library of hardware engineering skills organized by real engineering rol
> L70: - This repository is a collection of hardware skill documents, not an official built-in library for any single agen
> L77: - 48 hardware role skills plus 16 hardware design review skills with English and Chinese versions

## 星数曲线

```mermaid
xychart-beta
    title "Seahan1/hardware-agency-agents 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 26 --> 40
    line [27, 30, 31, 32, 33, 34, 35, 36, 38, 39, 39]
```

2026-11-07 27 → 2026-12-07 39（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `79de1b7aad19` · [字段定义](../../DATASET.md)*
