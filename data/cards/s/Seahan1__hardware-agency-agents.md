# Seahan1/hardware-agency-agents

⭐ 56 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Seahan1/hardware-agency-agents) · 个人维护 · 中文 README

**为 AI agent 提供硬件工程技能文档库，覆盖 PCB/嵌入式/电源/EMC 等领域**

面向硬件工程师的开源技能文档库，收录 51 个角色技能、8 个设计评审技能和 5 个专项技能，均提供中英双语版本，覆盖系统架构、PCB 实现、嵌入式硬件、电源、EMC、验证、SoC/FPGA 与通信接口共 10 个工程领域。技能以 Markdown 形式通过安装脚本装入 Codex 或 Claude Code 的技能目录，专项技能支持分析 datasheet、BOM、原理图、日志与波形，并可结合 KiCad CLI、JLCEDA Pro MCP、LCSC MCP 提取设计数据。README 声明其内容非任何平台的官方内置库，结论需用户自行对照数据手册与实测验证。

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

- 51 个角色技能 + 8 个评审技能 + 5 个专项技能，中英双语同步维护
- 专项技能覆盖 datasheet 对比、BOM 审计、原理图评审、日志与波形分析
- 支持 Codex 与 Claude Code 安装脚本，可选角色、语言过滤与版本标签
- 可选 KiCad CLI、JLCEDA Pro MCP、LCSC MCP 集成提取设计数据

## 适用场景

- 让 AI agent 按 STM32/电源/EMC 等角色辅助原理图评审
- 对 BOM 表做数量、漏件与 DNP 核对
- 板卡发布前按设计评审技能清单做 EVT/DVT 问题闭环
- 用 AI 分析串口日志或示波器波形 CSV 定位复位/超时问题

## 场景标签

 · 领域:电子硬件工程/开发工具

## 证据(README 行号)

> L14: `hardware-agency-agents` is an open-source library of hardware engineering skills. Choose a design or review role b
> L76: - This repository is a collection of hardware skill documents, not an official built-in library for any single agen
> L83: - 51 hardware role skills, 8 hardware design review skills and 5 specialized skills, all available in English and C

## 星数曲线

```mermaid
xychart-beta
    title "Seahan1/hardware-agency-agents 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 34 --> 58
    line [36, 38, 39, 41, 42, 43, 44, 47, 48, 49, 51, 52, 53, 55, 56, 56]
```

2026-12-02 36 → 2026-12-31 56（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b96dd26e3a3d` · [字段定义](../../DATASET.md)*
