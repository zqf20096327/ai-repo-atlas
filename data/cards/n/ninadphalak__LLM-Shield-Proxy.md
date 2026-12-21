# ninadphalak/LLM-Shield-Proxy

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/ninadphalak/LLM-Shield-Proxy) · [官网](https://llmshieldproxy.com) · 个人维护

**给 LLM 应用加自托管 PII 脱敏与还原的代理网关**

一个自托管的 OpenAI 兼容代理（Apache 2.0），在请求离开网络前把检测到的卡号、邮箱、电话、SSN、API key 等替换为替身，响应返回时（含流式响应跨分片场景）还原真实值，应用只需改 base_url。内置 16 类模式检测与熵基密钥检测，默认 fail-closed。附带 pii-leak-benchmark 泄漏测试、mcp-ssrf-check、chunk-invariance 测试工具。可作为 LiteLLM 内置 guardrail 使用，支持 Kubernetes/Helm 与 Redis 多副本部署。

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

- 可逆脱敏：请求替身化、响应还原，流式分片也能还原
- 默认 fail-closed：无法脱敏的请求不发送
- 附 pii-leak-benchmark 泄漏测试工具与自检命令
- LiteLLM 1.106.0+ 内置 guardrail 集成

## 适用场景

- LLM 应用调用外部供应商前脱敏请求中的个人数据与密钥
- 检测网关是否在流式响应中泄漏 PII
- 让 Claude Code/Codex 等编码代理经代理运行以保护会话数据

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L11: LLM-Shield-Proxy is a self-hosted, Apache 2.0 proxy for OpenAI-compatible APIs. It replaces the card
> L14: before your application sees it. Your app changes only its `base_url` and the key it sends.
> L24: |**Works with**|OpenAI, Gemini, DeepSeek, Groq, Ollama and any OpenAI-compatible endpoint; built into LiteLLM as a 

## 星数曲线

```mermaid
xychart-beta
    title "ninadphalak/LLM-Shield-Proxy 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 16 --> 23
    line [17, 18, 19, 20, 19, 20, 21, 22, 22]
```

2026-11-22 17 → 2026-12-21 22（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1abfdb396883` · [字段定义](../../DATASET.md)*
