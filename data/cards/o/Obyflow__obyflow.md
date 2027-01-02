# Obyflow/obyflow

⭐ 14 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Obyflow/obyflow) · [官网](https://obyflowapp.onrender.com) · 个人维护

**面向应用开发者的本地优先可观测性 CLI，用证据定位根因**

CLI-first 的可观测性工具：通过 Node.js 与 Python SDK 对 HTTP 请求、LLM 调用、LangChain 步骤、嵌入与向量库操作进行埋点，结构化事件存于本地 SQLite 并串联为 trace；提供 traces/errors/latency/investigate 等命令浏览证据、检测异常并给出置信度评级。AI 摘要与问答需自行配置 provider（anthropic/openai/gemini/ollama）；也可作为 MCP server 让编码 agent 用其自有模型调查错误。支持 OTLP 导出与多机收集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 SQLite 存储结构化事件，查看证据无需 LLM API key
- 追踪 HTTP、LLM 调用、LangChain 步骤、嵌入与向量库操作
- 可作为 MCP server 供编码 agent（如 Antigravity CLI）调用调查工具
- 导出 JSON/CSV/OpenTelemetry OTLP，含 token 用量与成本估算

## 适用场景

- 在终端排查 checkout 之类的线上错误并定位根因
- 追踪应用中 LLM 调用的延迟、token 用量与成本
- 让编码 agent 通过 MCP 自主调查最近一小时的错误
- 跨多台机器收集服务的 trace 与日志

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **AI-native, CLI-first observability for modern applications.** Trace and debug LLM calls, vector-store queries, and
> L56: No LLM key is needed to see the evidence. For an AI summary, choose a provider (`anthropic`, `openai`, `gemini` or 

## 星数曲线

```mermaid
xychart-beta
    title "Obyflow/obyflow 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-04 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fa925d5bc473` · [字段定义](../../DATASET.md)*
