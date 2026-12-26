# xvirobotics/metabot

⭐ 1,029 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/xvirobotics/metabot) · [官网](https://metabot.xvirobotics.com/) · 组织维护 · 中文 README

**自托管的个人 AI Agent 工作台，从 IM 聊天驱动多个编码引擎**

在自有机器上运行的个人 AI Agent 工作空间与核心控制台：通过飞书/Lark、Telegram、Slack、微信或 Web 调用 Codex CLI、Kimi Code、Gemini Antigravity 三类引擎。提供 Chat（多引擎切换、SSE 流式）、PM 项目树与里程碑、MetaMemory 跨会话知识库、Skill Hub 技能包、Agent Teams 并行任务派发（SQLite 持久化）。提供完整运行时安装脚本与独立 CLI 两种路径，数据全部落在本地目录，本地 Bearer Token 认证。要求 Node.js >= 22.19，由 XVI Robotics 以 MITNC-1.0 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从飞书/Lark、Telegram、Slack、微信或 Web 调用 Codex/Kimi Code/Gemini Antigravity 引擎
- Core Console 集成 Chat、PM 项目树、MetaMemory 知识库、Skill Hub、Agent Teams
- Agent Teams 支持并行任务派发、自动重试与 SQLite 持久任务状态
- 一键安装脚本与独立 CLI 两种安装路径，SHA256 校验发布包

## 适用场景

- 在飞书群或 Telegram 里随时给 AI 编码 Agent 派任务并跟进进度
- 在本地搭一个私有的多引擎 Agent 工作台管理个人项目
- 跨会话沉淀项目知识并用 Skill Hub 复用技能包
- 组建多个专业 Agent 队友并行处理开发任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: _A self-hosted personal AI agent workspace & Core Console (Chat, PM, Memory, Skills, Teams) powered by Codex CLI (GP
> L93: - **Chat** — multi-engine selector (`codex`, `kimi`, `antigravity`), live SSE streaming, tool call logs, output-fil
> L62: Codex is the default engine, with **latest Kimi Code** and **Gemini Antigravity (`agy` CLI)** as first-class altern

## 星数曲线

```mermaid
xychart-beta
    title "xvirobotics/metabot 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1007 --> 1031
    line [1009, 1010, 1012, 1013, 1015, 1014, 1015, 1013, 1014, 1015, 1018, 1023, 1027, 1028, 1029, 1029]
```

2026-11-27 1,009 → 2026-12-26 1,029（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `f94b8876207c` · [字段定义](../../DATASET.md)*
