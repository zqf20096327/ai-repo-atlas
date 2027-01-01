# jackccrawford/token-scout

⭐ 10 · Rust · MIT · 推送 2026-04-06 · [GitHub](https://github.com/jackccrawford/token-scout) · [官网](https://www.agentdoor.ai) · 个人维护

**给 AI agent 实时发现免费低价 LLM 端点的 CLI/MCP 工具**

Token Scout 每次查询时实时发现 LLM 模型：查询 OpenRouter 等 云端免费层供应商并探测本地 Ollama 实例，返回模型端点、兼容性画像（reasoning_format/tool_format/context 窗口等）与实时定价，供 agent 按成本门控、配额与任务约束路由到合适的模型。提供 Rust CLI 与 Python MCP server 两种形式，agent 拿到端点后直接调用模型，不经代理。面向自主 agent、agentic 框架与多模型工作流的使用者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时模型发现：OpenRouter live API + 本地 Ollama 网络探测 + 静态兜底三层
- 兼容性过滤：按推理标签格式、工具调用格式、最小上下文窗口等约束筛选
- 成本门控（TOKEN_SCOUT_MAX_COST）与每供应商配额跟踪
- 同时提供 Rust CLI（JSON-RPC）与 Python MCP server，可接入 Claude Code/Desktop

## 适用场景

- agentic 编码助手把摘要/检索等子任务路由到免费模型
- 多模型流水线按阶段挑选快/便宜/深上下文的模型
- 优先使用本地 Ollama 模型以控制推理成本
- 多 agent 共享实例并按配额防止单个 agent 耗尽供应商

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Live LLM model discovery for AI agents. Free and cheap inference, routed safely.**
> L7: Built for autonomous AI agents, agentic frameworks, and multi-model workflows. Works with Claude Code, OpenClaw, Her
> L9: **No proxy. No middleware. No latency tax.** Token Scout tells your agent where to go. The agent calls the model dir

## 星数曲线

```mermaid
xychart-beta
    title "jackccrawford/token-scout 星数(近 2 点)"
    x-axis ["2026-10-18", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-10-18 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e642fcef77b6` · [字段定义](../../DATASET.md)*
