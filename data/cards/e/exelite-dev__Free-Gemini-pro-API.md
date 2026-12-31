# exelite-dev/Free-Gemini-pro-API

⭐ 74 · HTML · MIT · 推送 2026-11-24 · [GitHub](https://github.com/exelite-dev/Free-Gemini-pro-API) · 个人维护

**自托管 API 代理：将 Gemini 等网页会话转为 OpenAI/Anthropic 兼容接口**

基于 FastAPI 的自托管 AI 代理服务器，将 Google Gemini、DeepSeek（V3/R1，含 PoW 求解器）和 ChatGPT 网页会话转换为 OpenAI 兼容与 Anthropic 兼容的 API 端点，支持 SSE 流式输出、reasoning_content 思考流、工具调用 JSON Schema 注入、多账号轮询与 cookie 自动刷新。提供带波斯语界面的管理面板（账号管理、API 密钥、流量图表、Playground）。使用需自备 Google 账号 cookie 凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 双格式兼容端点（/v1/chat/completions 与 /v1/messages）
- 账号池轮询负载均衡、冷却故障转移与后台 cookie 自动刷新
- DeepSeek-R1/Gemini Extended 的实时 reasoning_content 思考流
- Chrome 扩展自动同步 cookie 轮换与波斯语管理面板

## 适用场景

- 让仅支持 OpenAI/Anthropic API 格式的客户端接入 Gemini 网页会话
- 管理多个 Gemini 账号做轮询与故障转移
- 在管理面板 Playground 中直接测试各模型对话

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L24: **A high-performance, self-hosted AI proxy server that translates Google Gemini, DeepSeek (V3 & R1 with automatic P
> L42: |🤝 **OpenAI Compatible**|Drop-in replacement for `POST /v1/chat/completions` and `GET /v1/models`|
> L43: |🔶 **Anthropic Compatible**|Dual `POST /v1/messages` and `POST /anthropic/v1/messages` support|

## 星数曲线

```mermaid
xychart-beta
    title "exelite-dev/Free-Gemini-pro-API 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 30 --> 78
    line [34, 35, 37, 40, 53, 57, 59, 62, 63, 64, 67, 68, 70, 72, 74, 74]
```

2026-12-02 34 → 2026-12-31 74（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `8ebf2a8e04ff` · [字段定义](../../DATASET.md)*
