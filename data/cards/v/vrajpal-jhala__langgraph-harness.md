# vrajpal-jhala/langgraph-harness

⭐ 33 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/vrajpal-jhala/langgraph-harness) · [官网](https://vrajpal-jhala.github.io/langgraph-harness/) · 个人维护

**自托管的 GitLab/GitHub AI 编码代理平台**

基于 LangGraph 构建的自托管 AI 编码代理平台，面向使用 GitLab 和 GitHub 的开发团队。包含四种代理：MR Review 在 webhook 事件触发时读取 diff 并发布评论；Work Item Resolve 与 Task Resolve 在 Kata Containers 沙箱 VM 内自主解决 issue 或任务并开草稿 MR；Chat 提供带工具访问的交互助手，敏感工具调用需人工审批。通过 OpenRouter、Gemini、Groq 或本地 Ollama/sglang 实例接入 LLM，Docker Compose 自托管部署，MIT 许可。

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

- 四种代理：MR 评审、issue/任务自主解决、带工具的项目上下文聊天
- Kata Containers 独立沙箱 VM，每条运行持久检查点可断点恢复
- 评论发布前筛查、运行中异常检测与纠正的守护机制
- 多 LLM 提供商支持，含本地 Ollama/sglang

## 适用场景

- 自动评审 merge request 和 pull request
- 指派 issue 让代理自主修复并提交草稿 MR
- 在自建基础设施上运行编码代理而非托管服务
- 与了解项目上下文的代理对话查询和操作仓库

## 场景标签

`代码审查` `编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L5: **Self-hosted AI coding agent platform for GitLab and GitHub, built with LangGraph**
> L7: Reviews merge and pull requests, resolves issues and tasks autonomously, and chats with full project context — remem
> L47: - **Agent** — Multi-provider LLM (OpenRouter, Gemini, Groq, Ollama, or sglang) with GitLab and GitHub MCP tools and

## 星数曲线

```mermaid
xychart-beta
    title "vrajpal-jhala/langgraph-harness 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-10 33 → 2026-12-09 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6360c2fb93ff` · [字段定义](../../DATASET.md)*
