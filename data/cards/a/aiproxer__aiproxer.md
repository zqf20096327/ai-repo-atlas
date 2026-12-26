# aiproxer/aiproxer

⭐ 24 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/aiproxer/aiproxer) · [官网](https://github.com/aiproxer/aiproxer) · 组织维护

**AI agent 与多家模型服务之间的 API 代理网关**

位于 AI agent 与模型服务之间的代理：将 OpenAI、Anthropic、Google Gemini 等 API 格式实时互译，使任一受支持的 agent 可调用任一受支持的模型；支持把已有的订阅账号桥接到其他 agent 使用。提供多提供商自动故障转移、工具调用修复、流恢复、多密钥轮换、用量计量与 Prometheus/OpenTelemetry 监控。当前为 Alpha 预发布版本，配置格式可能随版本变更；另有一个闭源的企业版作为独立商业产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在 OpenAI/Anthropic/Gemini API 格式间实时互译，任意 agent 接任意模型
- 140+ 提供商开箱即用，含企业云与本地运行时（Ollama、llama.cpp、vLLM）
- 多提供商故障转移、工具调用修复与流恢复
- 密钥泄漏检测与脱敏、默认仅本地监听

## 适用场景

- 让 Claude Code 等编码 agent 使用其官方不支持的其他模型
- 把已有的各家订阅与 API key 统一接到自己的 agent 工作流
- 长时 agent 会话中在提供商故障时自动切换、避免会话中断
- 集中观测与控制全部 AI 流量和用量支出

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: AIProxer sits between your AI agents and the models they use. Your favourite coding agent can talk to any provider, 
> L12: → AIProxer translates between AI APIs on the fly, so any supported agent can use any supported model.
> L26: - **Works with the agents you already use.** AIProxer speaks the OpenAI (Responses and Chat Completions), Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "aiproxer/aiproxer 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `da0fb44ff9d0` · [字段定义](../../DATASET.md)*
