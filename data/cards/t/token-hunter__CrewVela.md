# token-hunter/CrewVela

⭐ 30 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/token-hunter/CrewVela) · [官网](https://github.com/token-hunter/CrewVela/blob/main/docs/downloads.md) · 个人维护 · 中文 README

**给开发者的桌面多 Agent 协作工作台：组 Bot 群聊分派任务**

基于 Tauri 2、React 与 TypeScript 的桌面应用，将 Claude Code、Codex 等 9 个 Agent 系列接入统一工作台，提供普通聊天、Bots 群聊与独立 CLI 会话三种协作流程，支持@点名、按顺序回复、只读并行问答、跨会话搜索、任务模板、Bot 日报、共享任务清单与项目交接。各 Agent 沿用本机已有的 CLI、账号与模型配置，应用本身不做模型推理。Windows 提供安装包，macOS 提供源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 接入 9 个 Agent 系列（Claude Code/Codex/Antigravity/Kimi Code 等），沿用各 Agent 原生账号与权限
- Bots 群聊支持@点名、按顺序回复与只读并行问答，含共享任务与执行明细
- 内置 GitHub、Firecrawl、飞书、ComfyUI 等连接器与多 Agent Skills/MCP 管理
- 绑定飞书群@机器人提问，支持流式卡片回复与定时提醒

## 适用场景

- 让实现与审查等固定角色 Bot 组成群聊分工协作
- 绑定飞书群，在群里直接@机器人提问和接收定时提醒
- 跨会话搜索历史消息并收藏常用指令为模板复用
- 在独立终端间交接项目，把简报与进展带给接手 Agent

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: 在桌面上用 Claude Code、Codex 等 Agent 协作。把常用角色组进 Bots 群聊，分派任务、查看执行结果，也能在飞书群里直接提问。
> L110: ## 接入你已经在用的 Agent
> L206: **模型请求在哪里运行？** 请求发送到你为对应 Agent 配置的模型服务。CrewVela 是本机桌面工作台，不代表模型离线推理。

## 星数曲线

```mermaid
xychart-beta
    title "token-hunter/CrewVela 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-19"]
    y-axis "stars" 12 --> 31
    line [13, 17, 22, 23, 25, 26, 28, 29, 30, 30]
```

2026-11-27 13 → 2026-12-19 30（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6589d2e7ed62` · [字段定义](../../DATASET.md)*
