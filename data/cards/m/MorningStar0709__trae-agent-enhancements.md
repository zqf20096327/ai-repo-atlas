# MorningStar0709/trae-agent-enhancements

⭐ 17 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/MorningStar0709/trae-agent-enhancements) · [官网](https://github.com/MorningStar0709/trae-agent-enhancements) · 个人维护 · 中文 README

**为 Trae IDE 用户提供 Agent 规则/技能/记忆增强包**

面向 Trae IDE 的规则与技能集合：8 条规则负责任务路由与行为约束，38 个技能覆盖设计、编码、调试、提交到记忆维护的开发流程，并通过 Core Memory 与 MCP Memory 双轨系统实现跨会话知识积累。任务按 S/M/L 自动分级，每个技能要求产出可验证证据。提供 npm 安装器区分中国版（trae.cn）与国际版（trae.ai），面向中文团队做了触发词与文档的中文适配，Windows 环境以 PowerShell 为主要命令语法。部分技能依赖额外配置的 MCP Server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 条规则 + 38 个技能的三层架构（规则路由→技能执行→记忆学习）
- Core Memory + MCP Memory 双轨跨会话记忆
- T-Shirt Sizing 任务分级与闭环质量验证机制
- npx 安装器区分 trae.cn / trae.ai 两个版本

## 适用场景

- 让 Trae IDE 中的 Agent 按预置技能走规范的开发/调试/提交流程
- 团队希望 Agent 积累经验教训避免重复犯错
- 中文团队使用中文触发词驱动 Agent 工作流
- Windows 环境下获得 PowerShell 命令与端口恢复等适配

## 场景标签

`提示工程` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Trae AI Agent Enhancements** is a Trae AI Agent rules and skills collection for Trae IDE. It provides Rule-based 
> L19: |Layer|Count|Responsibility|
> L22: |**Skills**|38|Professional toolboxes covering design → coding → debugging → commit → completion → memory|

## 星数曲线

```mermaid
xychart-beta
    title "MorningStar0709/trae-agent-enhancements 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-30 17 → 2026-12-29 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a8f58d822c8b` · [字段定义](../../DATASET.md)*
