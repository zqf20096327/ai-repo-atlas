# BerryUIKI/CowBot

⭐ 64 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/BerryUIKI/CowBot) · [官网](https://cowbot.top) · 个人维护

**本地优先的 Rust 多智能体协作工作台，含 CLI/桌面/自托管服务器**

以 Rust 实现的多智能体协作平台：角色化 agent 在频道中协作，带任务树、工具调用循环、审批策略与审计日志。Phase 1 本地 MVP 完成，Phase 2 提供自托管团队服务器（工作区角色、邀请、WebSocket、Docker 部署）。数据持久化用嵌入式 SQLite（含 FTS5 检索），上下文管理含 token 用量统计与自动压缩。提供桌面安装包（未签名）、CLI 源码构建与 mock provider 离线测试；代码签名仍是待办事项。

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

- 角色化 agent 团队：roles/goals/backstories、工具调用循环与顺序工作流
- 审批体系：5 种审批模式、静态风险分级、工作区 allow/ask/deny 规则与审计
- OpenAI/Anthropic 三种 API 协议接入，含 DeepSeek、Ollama、OpenRouter 端点
- CLI、Tauri 桌面应用与自托管服务器（Docker/Compose + Caddy）多形态交付

## 适用场景

- 在本地桌面组建多角色 agent 团队处理任务
- 自托管团队服务器供成员通过邀请码协作
- 通过 CLI 以 cowbot.toml 配置批量运行 agent 任务
- 用 git worktree 让任务在独立分支工作树中执行

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4:  An open-source, local-first multi-agent collaboration platform built in Rust.
> L20: CowBot brings role-based agent teams, tasks, and channel-based collaboration into one modular platform. It draws on
> L43: |Model providers|OpenAI Chat Completions, Anthropic Messages, and OpenAI Responses endpoints, including DeepSeek, O

## 星数曲线

```mermaid
xychart-beta
    title "BerryUIKI/CowBot 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 69
    line [5, 11, 15, 21, 33, 41, 49, 64]
```

2026-12-10 5 → 2026-12-18 64（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `3ddd48cedabb` · [字段定义](../../DATASET.md)*
