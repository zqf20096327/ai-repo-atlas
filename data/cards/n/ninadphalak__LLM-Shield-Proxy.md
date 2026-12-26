# ninadphalak/LLM-Shield-Proxy

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ninadphalak/LLM-Shield-Proxy) · [官网](https://llmshieldproxy.com) · 个人维护

**自托管代理：请求发给 LLM 提供商前替换个人数据与密钥，回复中原样还原**

自托管的 Apache 2.0 HTTP 代理，部署在本机网络内：对发往 OpenAI/Anthropic 或任意 OpenAI 兼容上游的请求检测卡号、邮箱、电话、SSN、API 密钥等并以替身值替换，回复（含流式）返回前把真实值还原。应用只需改 SDK 的 base_url 与 key。提供 Docker 镜像、pip 包、LiteLLM guardrail、Open WebUI compose、Kubernetes Helm、MCP 网关与 Envoy ext_proc 等接入路径，会话金库支持 Redis 共享，默认 FAIL_CLOSED：无法脱敏的请求不发出。README 明确检测不完整，人名需额外配置 ONNX 模型或内部服务才会替换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 请求出网前对 16 类个人数据与密钥做可逆掩码，回复中原值还原
- 默认 FAIL_CLOSED：无法脱敏的请求不发送
- 多种接入路径：Docker/pip、LiteLLM guardrail、Open WebUI、Helm、MCP、Envoy ext_proc
- 内置 pii-leak-benchmark 泄漏自检工具与延迟测量脚本

## 适用场景

- 让现有 OpenAI/Anthropic SDK 应用在不改代码逻辑的情况下脱敏出网请求
- 在 LiteLLM 或 Open WebUI 等已有网关前加一层 PII 防护
- 合规场景下避免个人数据与密钥离开自有网络

## 场景标签

 · 领域:LLM 基础设施/安全代理

## 证据(README 行号)

> L21: LLM-Shield-Proxy is a self-hosted, Apache 2.0 HTTP proxy. It replaces the card numbers, emails,
> L149: recipes for LiteLLM, Open WebUI, n8n, OpenRouter, the Vercel AI SDK, LangChain and coding agents.

## 星数曲线

```mermaid
xychart-beta
    title "ninadphalak/LLM-Shield-Proxy 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-26"]
    y-axis "stars" 18 --> 23
    line [19, 20, 19, 20, 21, 22, 22]
```

2026-11-27 19 → 2026-12-26 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e59656a01217` · [字段定义](../../DATASET.md)*
