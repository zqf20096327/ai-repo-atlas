# TencentCloud/Octop

⭐ 13,813 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/TencentCloud/Octop) · [官网](https://octop.cloud) · 组织维护 · 中文 README

**自托管多用户多智能体 AI 助手平台**

开源自托管 AI 助手平台，单进程内运行 Web 控制台、CLI、IM 渠道（飞书/钉钉/QQ/微信/Telegram 等）与 cron 自动化，数据存于 ~/.octop/（默认 SQLite，可选 PostgreSQL）。每个用户可配置多个专家 agent，含 AgentTeams 协调器（Beta）、Octop Memory 记忆、RAG 知识库、插件市场、OAuth/MCP 连接器与浏览器/终端自动化。通过 ACP 双向接入 IDE 编码代理，支持委派给 OpenCode/Claude Code。提供 macOS/Linux/Windows 安装脚本与桌面客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多用户 JWT 隔离与工具审批、shell 命令护栏、PII 脱敏
- IM 渠道桥接：飞书/钉钉/QQ/微信/Telegram/Discord 等
- Octop Harness/Gateway/Memory/Browser 四个运行时组成单进程
- ACP 双向：对外提供 stdio ACP 服务，对内委派 OpenCode/Claude Code

## 适用场景

- 家庭共享一个管理员账号，各成员使用不同专家 agent
- 通过飞书/钉钉群聊把任务路由给 agent 处理
- 用自然语言配置 cron 定时任务
- 把编码任务委派给 OpenCode/Claude Code 等 IDE 代理

## 场景标签

`AI 助手` `多智能体` `Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L28: **Octop** is an open-source, self-hosted AI assistant. It's not just a tool — it's a digital life form that can ope
> L55: Octop is a self-hosted AI assistant platform for households and small teams. It runs a single process that serves a
> L84: - **Octop Harness** — Agent runtime: model routing, tools, skills, and conversation checkpointing.

## 星数曲线

```mermaid
xychart-beta
    title "TencentCloud/Octop 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 12190 --> 13960
    line [12337, 12422, 12491, 12525, 12592, 12622, 12640, 12686, 12743, 12752, 12799, 12952, 12984, 13058, 13215, 13280, 13356, 13396, 13479, 13523, 13559, 13606, 13618, 13622, 13696, 13748, 13813]
```

2026-11-24 12,337 → 2026-12-23 13,813（+1,476）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `d8c6020038b7` · [字段定义](../../DATASET.md)*
