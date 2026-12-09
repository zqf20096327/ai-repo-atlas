# hexagon-codes/hexclaw

⭐ 33 · Go · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/hexagon-codes/hexclaw) · [官网](https://hexclaw.net) · 组织维护 · 中文 README

**自托管 Go AI Agent 服务：连接多模型、工具、知识与自动化**

用 Go 编写的可自托管 Agent 服务，把模型调用、工具执行、知识检索、长期记忆和定时任务集成在同一服务中；支持 ReAct 工具循环、MCP Server、Markdown Skill、插件与场景包扩展，内置小学 K12 辅导场景（作业批改、错题复习、学情档案）。可通过桌面客户端（作为本地 Sidecar）、HTTP API/WebSocket、以及飞书/钉钉/Telegram/Discord 等消息渠道使用。提供二进制、go install、源码构建与 Docker 部署；模型任务需配置在线 Provider 凭据或本地 Ollama。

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

## 能力要点

- 多模型接入：DeepSeek、OpenAI、Anthropic、通义千问、Gemini、Ollama 及 OpenAI 兼容服务
- 工具与扩展：内置搜索、浏览器、Computer Use、沙箱代码执行，支持 MCP Server 与 Markdown Skill
- 知识库与记忆：文档/PDF/图片摄取，全文与向量混合检索，持久化会话与长期记忆
- 自动化：Cron、Heartbeat、Webhook 与多步骤工作流，结果投递到已配置渠道

## 适用场景

- 自托管一个接入多模型的个人 Agent 服务
- 在飞书/钉钉/Telegram 等 IM 中使用对话式助手
- 通过桌面客户端进行 K12 作业图片批改与学情管理
- 用 Cron/Webhook 配置定时与事件触发的自动化任务

## 场景标签

`聊天机器人` `Agent 记忆` `工作流自动化` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L11: HexClaw 是用 Go 编写的 Agent 服务，可独立运行，也可作为 HexClaw Desktop 的本地 Sidecar 或云端后端。它把模型调用、工具执行、知识检索、长期记忆和定时任务集成到同一服务中，通过桌面客户端、
> L137: |Agent 运行时|ReAct 工具循环、流式回复、工具调用记录和运行事件；支持规划执行、反思等提示策略，以及 Agent 路由与团队协作|

## 星数曲线

```mermaid
xychart-beta
    title "hexagon-codes/hexclaw 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-20", "2026-11-26", "2026-12-09"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-10 31 → 2026-12-09 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4d33a24c8fa8` · [字段定义](../../DATASET.md)*
