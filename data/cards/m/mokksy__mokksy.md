# mokksy/mokksy

⭐ 57 · Kotlin · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/mokksy/mokksy) · [官网](https://mokksy.dev) · 组织维护

**本地 LLM/Agent API 模拟服务器：离线测试接入代码**

用于测试调用 LLM、Agent 与 HTTP API 代码的模拟服务器：以单一 Rust 原生二进制实现，模拟 OpenAI、Anthropic、Gemini、Ollama、MCP、A2A 等 API。测试代码保留原有 SDK，仅改 base URL 即可指向 mock 端点。支持逐块发送 SSE/NDJSON 流式响应、脚本化错误（429、断连）、工具调用序列、WebSocket 与 webhook 回调，并通过 admin API 的请求日志验证请求。提供 TypeScript、Python、Java、Kotlin 四种客户端及 pytest 插件，也可通过 HTTP admin API 或 YAML stub 文件使用。1.0 处于预览阶段，API 可能变动；admin API 无认证，共享服务器需置于可信网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模拟 OpenAI/Anthropic/Gemini/Ollama/MCP/A2A 六类 API，支持流式、工具调用、embeddings
- 真实线格式：SSE/NDJSON 逐块发送，可脚本化错误、慢响应与断连
- 请求日志（journal）支持按序验证请求、回复与 webhook
- 四种语言客户端同构 API，另有 HTTP admin API 与 YAML stub 无客户端用法

## 适用场景

- 在 CI 中本地测试 LLM 集成代码，无需 API key 和费用
- 测试 UI 对流式回答（含中断、限流）的处理逻辑
- 验证 agent 的工具调用顺序与工具结果处理
- 模拟第三方 REST/WebSocket API 测试应用行为

## 场景标签

 · 领域:开发工具/测试

## 证据(README 行号)

> L5: **A mock server for testing code that calls LLMs, agents and HTTP APIs.**
> L22: Mokksy stands in for **OpenAI, Anthropic, Google Gemini, Ollama, MCP, A2A** and any other HTTP API while your tests
> L23: Your code keeps its real SDK and only changes the base URL. It is one native server written in Rust, with clients f

## 星数曲线

```mermaid
xychart-beta
    title "mokksy/mokksy 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 52 --> 58
    line [53, 55, 56, 57, 57]
```

2026-12-12 53 → 2027-01-02 57（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a0ab9b157902` · [字段定义](../../DATASET.md)*
