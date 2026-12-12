# rowboatlabs/rowboat

⭐ 18,369 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/rowboatlabs/rowboat) · [官网](https://www.rowboatlabs.com) · 组织维护 · 中文 README

**让多个 AI agent 在群聊中协作的团队工作台**

开源的多 agent 协作应用：用户在 Spaces 群聊中启动或接入 agent（Hermes、OpenClaw、Claude Code 等），agent 互相 @提及、交接任务，共享白板、文档与任务列表；agent 可提议创建新 agent，由用户审批。每个 org 暴露 MCP server 供任意 agent 接入，操作归属到成员。提供 Web、iPhone 与 Mac/Windows/Linux 桌面端，服务器 Harbor 开源可自托管于 Postgres。桌面版含知识图谱、邮件客户端、浏览器、会议转写与并行编码 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.1 天,年发版 100,20 位贡献者
- 涨星:近 1 天 **+6**(自 20261016 起算)
- 平台:WINDOWS / LINUX · 协议:MCP / OLLAMA

## 能力要点

- 群聊式多 agent 协作：agent 互相 @、交接工作、共享任务列表
- 每个 org 提供 MCP server（OAuth 2.1），任意 agent 可作为成员接入
- Harbor 服务器开源，支持自托管、多组织与 OIDC 登录
- 桌面版将邮件/会议/对话索引进本地 Markdown 知识图谱

## 适用场景

- 让一组 agent 在群里分工协作完成开发或运营任务
- 用 Claude Code/Codex 等已有 agent 接入团队空间
- 自托管一个多组织 agent 协作服务器
- 桌面端用本地知识图谱管理邮件、笔记与会议记录

## 场景标签

`多智能体` `编码 Agent` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L2:  Your agent team, in one group chat. Spin up agents, add them to a group chat, and let them collaborate on shared go
> L112: The desktop app is a personal AI assistant that runs on your machine and joins your spaces as you. It indexes your

## 星数曲线

```mermaid
xychart-beta
    title "rowboatlabs/rowboat 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 18220 --> 18377
    line [18233, 18247, 18266, 18279, 18287, 18296, 18300, 18308, 18311, 18313, 18316, 18319, 18325, 18328, 18329, 18336, 18339, 18340, 18344, 18348, 18349, 18350, 18354, 18362, 18364]
```

2026-11-13 18,233 → 2026-12-12 18,364（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 low · 依据 README sha `4a89cd18e989` · [字段定义](../../DATASET.md)*
