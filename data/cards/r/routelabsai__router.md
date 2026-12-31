# routelabsai/router

⭐ 14 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/routelabsai/router) · [官网](https://pypi.org/project/routelabs-router/) · 组织维护

**面向编码代理与敏感负载的本地优先本地/云混合 LLM 路由网关**

一个隐私优先的推理控制平面：以本地运行时（默认 Ollama，也可配 llama.cpp、LM Studio、vLLM 等 OpenAI 兼容本地服务）执行请求，按隐私、成本、延迟与任务复杂度决定请求留在本地还是升级到云端，并可通过 HTTP 头或模型别名控制路由行为。提供 OpenAI 兼容与 Anthropic 兼容端点、流式输出、embeddings、工具调用与请求级路由追踪。面向 AI 应用开发者、本地优先用户与代理工作流开发者，非终端用户聊天应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 /v1/chat/completions、/v1/responses 与 Anthropic 兼容 /v1/messages 端点
- 隐私感知路由与验证感知升级，本地优先、云端回退
- 响应头输出路由决策（target/provider/model/reason）可追溯
- 确定性隐私基准套件，可在 CI 中运行且不发送数据到模型

## 适用场景

- 已用 OpenAI/Anthropic 风格客户端，仅改 base_url 接入本地优先路由
- 敏感或代码类请求强制留在本地，其余升级云端
- 为编码代理（Claude Code、Cline、Cursor 等）配置网关与工具风险策略

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: `RouteLabs Router` is a privacy-first inference control plane for coding agents,
> L23: It is designed to feel like a practical gateway, not just a routing idea:
> L87: If you want a runtime and routing layer you can plug into your own tools, this is exactly that.

## 星数曲线

```mermaid
xychart-beta
    title "routelabsai/router 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b8a2fff5766d` · [字段定义](../../DATASET.md)*
