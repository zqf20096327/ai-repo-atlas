# rowboatlabs/rowboat

⭐ 18,354 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/rowboatlabs/rowboat) · [官网](https://www.rowboatlabs.com) · 组织维护 · 中文 README

**多智能体群聊协作平台，可自托管服务器**

Rowboats 提供一个让用户创建多个 AI agent 并加入群聊协作的空间（Spaces）：agent 互相 @mention、交接任务、共享白板/文档/任务列表，新 agent 需用户批准后入群。可一键启动内置 agent 或通过 MCP 接入已有 agent（如 Claude Code）；每个组织暴露一个 MCP 服务器。服务端 Harbor 开源于本仓库 apps/harbor，基于 Postgres，支持 pnpm 源码运行与 Dockerfile 部署，使用 OIDC 登录与邀请制成员管理。提供 Web、iPhone App 与 Mac/Windows/Linux 桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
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

- 每个组织暴露 MCP 服务器（streamable HTTP），OAuth 2.1 认证
- Harbor 服务器开源于 apps/harbor，支持单组织与多组织部署
- agent 生成的消息以"Name (via agent)"形式归因
- 桌面端将邮件/会议/对话索引进本地 Markdown 知识图谱

## 适用场景

- 让多个 agent 在群聊中协作完成同一项目任务
- 通过 MCP 把已有的 Claude Code 等 agent 接入团队空间
- 自托管 Harbor 服务器为团队搭建协作空间

## 场景标签

`多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L65: Running your own setup? Bring any agent over MCP or self-host the server.
> L81: Harbor is the Spaces server. It is open source, in this repo at `apps/harbor`, and it is what Rowboat's hosted serv

## 星数曲线

```mermaid
xychart-beta
    title "rowboatlabs/rowboat 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 18127 --> 18370
    line [18147, 18151, 18157, 18177, 18233, 18247, 18266, 18279, 18287, 18296, 18300, 18308, 18311, 18313, 18316, 18319, 18325, 18328, 18329, 18336, 18339, 18340, 18344, 18348, 18349, 18350, 18350]
```

2026-11-08 18,147 → 2026-12-08 18,350（+203）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 low · 依据 README sha `f3df2a9780dc` · [字段定义](../../DATASET.md)*
