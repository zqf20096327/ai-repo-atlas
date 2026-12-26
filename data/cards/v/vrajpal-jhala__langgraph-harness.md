# vrajpal-jhala/langgraph-harness

⭐ 34 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/vrajpal-jhala/langgraph-harness) · [官网](https://vrajpal-jhala.github.io/langgraph-harness/) · 个人维护

**自托管 AI 编码代理平台：审查 MR/PR 并自主处理 issue**

基于 LangGraph 构建的自托管编码代理平台，接入 GitLab 与 GitHub，提供四类 harness：Webhook 触发的 MR/PR 审查、issue 自主解决（在 Kata Containers 隔离 VM 中运行并开 draft MR）、自由文本任务循环、带工具访问的交互式 Chat。共享基础包括评论发布前筛查、运行中异常检测与纠正、持久化 checkpoint 恢复。前端为 React 管理界面，后端为 Elysia API + LangGraph agent，LLM 支持多提供商。README 注明未与 LangChain 或 GitLab/GitHub 官方关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类 harness：MR 审查、Work Item Resolve、Task Resolve、Chat
- 代码修改运行在 Kata Containers 独立沙箱 VM 中
- 评论发布前筛查 + 运行中纠错 + 持久化 checkpoint 断点恢复
- 多提供商 LLM：OpenRouter、Gemini、Groq、Ollama、sglang

## 适用场景

- 让 agent 自动审查团队的 merge/pull request 并发评论
- 把 GitLab issue 指派给 agent 在沙箱中自主解决
- 定时或按需用自然语言启动编码任务
- 部署自托管的、可审批敏感操作的代码助手

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: **Self-hosted AI coding agent for GitLab and GitHub, built with LangGraph**
> L7: The stations of a software factory, running in production: reviews merge and pull requests, resolves issues and task
> L25: - 🔍 **MR Review** — fires on webhook events, reads the diff, drafts comments, publishes them. No polling, no manual

## 星数曲线

```mermaid
xychart-beta
    title "vrajpal-jhala/langgraph-harness 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-19", "2026-12-26"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-27 33 → 2026-12-26 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a9aadb251372` · [字段定义](../../DATASET.md)*
