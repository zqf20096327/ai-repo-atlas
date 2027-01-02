# youpele52/bigbud

⭐ 53 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/youpele52/bigbud) · [官网](https://bigbud.app) · 个人维护

**知识工作者的开源 AI 工作台：统一管理多个 AI agent**

面向知识工作者（研究、写作、软件开发）的桌面应用，将对话、文件、笔记与多个 AI agent 集中在同一工作区。用户接入已有的 AI 订阅，按需选择 provider、harness 与模型。关键机制包括：Orchestra 多 agent 并行编排与任务交接、Quick Open 全局搜索、SSH 远程项目与 Linux 服务器远程后端、定时任务、Computer Use（浏览器与桌面控制）、本地运行的语音听写。桌面版提供安装包，也可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 统一接入：Codex、Claude、Copilot、OpenCode、Cursor 等
- Orchestra 支持 agent 并行运行与任务交接
- Computer Use：内置浏览器与桌面应用控制（需 Full access 授权）
- 语音听写本地运行，无需 OpenAI API key

## 适用场景

- 把研究、写作、编码任务分派给不同的 AI agent 并行推进
- 通过 SSH 在自己的服务器上持续运行对话与终端
- 让 agent 操控浏览器或桌面应用完成多步操作
- 用语音口述提示词替代打字

## 场景标签

`多智能体` `GUI 自动化` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L16: - **Multiple providers** — Use Codex, Claude, Copilot, OpenCode, Pi, Cursor, and more from one workspace.
> L78: Open **Quick actions → Orchestrate** to split a task between agents, run them in parallel, or pass work from one to

## 星数曲线

```mermaid
xychart-beta
    title "youpele52/bigbud 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 36 --> 54
    line [37, 38, 39, 41, 51, 52, 51, 53, 53]
```

2026-12-04 37 → 2027-01-02 53（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a9c2e52b0993` · [字段定义](../../DATASET.md)*
