# EvanZhang008/open-walnut

⭐ 132 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/EvanZhang008/open-walnut) · [官网](https://openwalnut.dev) · 个人维护

**自托管网页应用：集中管理本地与远程 Claude Code 会话**

以网页界面运行 Claude Code 会话的自托管应用：每个项目设一个 lead agent，由 CEO agent 统一调度，会话在 SSH 断开或浏览器关闭后继续运行，无需 tmux；提供按会话的 diff 审查（基于会话历史重建）、任务管理、Markdown 笔记与长期记忆、本地关键词与向量检索。所有 AI 回合经由用户已登录的 Claude Code 执行，支持 Anthropic 账号、Bedrock、Vertex 登录方式。提供一行安装脚本、Homebrew、Mac 应用与 npm 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地与 SSH 远程主机的会话统一由守护进程托管，断连后可恢复
- 按会话历史重建 diff，支持行级评论并回传同一会话
- CEO/lead/worker 的组织化 agent 结构与任务、笔记、记忆集成
- MIT 许可、自托管、无遥测，数据以 JSON/YAML/Markdown/SQLite 存于本地

## 适用场景

- 在浏览器中同时管理多个本地和远程开发机上的 Claude Code 会话
- SSH 断开后让编码任务继续运行并回来看历史
- 对每个会话的改动做行级代码审查
- 用任务、笔记和记忆组织 AI 辅助的日常工作

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L37: laptop or on a remote dev box over SSH. Plugins add your own apps. Open Walnut is
> L48: - **Claude Code workspace**: Run and monitor multiple Claude Code sessions side by side
> L76: That is the whole AI setup. Every AI turn Walnut runs is a Claude Code session: Quick question (the Walnut agent), 

## 星数曲线

```mermaid
xychart-beta
    title "EvanZhang008/open-walnut 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 131 --> 145
    line [140, 142, 143, 144, 137, 138, 139, 132, 132]
```

2026-11-22 140 → 2026-12-21 132（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1ddd9ed13e68` · [字段定义](../../DATASET.md)*
