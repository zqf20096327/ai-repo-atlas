# BerryUIKI/CowBot

⭐ 97 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/BerryUIKI/CowBot) · [官网](https://cowbot.top) · 个人维护

**本地优先的多 Agent 协作工作台：角色化代理在频道中协同干活**

以 Rust 实现的开源多 Agent 协作平台，Phase 1 本地离线 MVP 完成，Phase 2 自托管团队模式（服务器、工作区角色与邀请、协作 API、Docker 部署）里程碑 2.1–2.5 已实现。核心机制包括角色/目标/工具调用循环与顺序工作流、任务树与调度器、五种权限模式与审批审计、SQLite 本地持久化、git worktree 隔离、FTS5 记忆检索。桌面端提供 Windows/macOS/Linux 安装包，也可从源码构建或以 CLI/自托管服务器运行；代码签名尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 角色化 Agent 团队：频道协作、@Agent 提及触发任务、顺序工作流与上下文链
- 五种权限模式（Auto/Manual/Accept edits/Plan/Bypass）与来源可溯的审计记录
- 自托管服务器：Argon2id 账户、邀请制工作区、WebSocket 流、Docker/Compose 部署
- 支持 OpenAI/Anthropic/OpenAI Responses 三种 API 协议及本地 Ollama 连接，13 种界面语言

## 适用场景

- 在一台电脑上组建规划/编码/审查的编程团队并审查每次文件写入
- 本地运行 Ollama 模型让请求不出本机
- 用 Docker Compose 自托管团队工作区并邀请成员协作

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L4:  An open-source, local-first multi-agent collaboration platform built in Rust.
> L20: CowBot brings role-based agent teams, tasks, and channel-based collaboration into one modular platform. It draws on
> L44: |CLI|`init`, `run`, `tools`, `export`, `import`, `channel`, `message`, and `memory`, with optional `cowbot.toml` co

## 星数曲线

```mermaid
xychart-beta
    title "BerryUIKI/CowBot 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 0 --> 106
    line [5, 11, 15, 21, 33, 41, 49, 64, 75, 79, 86, 97, 97]
```

2026-12-10 5 → 2026-12-26 97（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c50d23c0e317` · [字段定义](../../DATASET.md)*
