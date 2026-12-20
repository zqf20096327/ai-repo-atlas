# ninadphalak/LLM-Shield-Proxy

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/ninadphalak/LLM-Shield-Proxy) · [官网](https://llmshieldproxy.com) · 个人维护

**自托管代理：在请求发往 LLM 服务商前替换其中的个人信息与密钥**

面向 OpenAI 兼容 API 的自托管代理，将检测到的卡号、邮箱、电话、SSN、API 密钥等替换为替身，回复返回时再将真实值还原，流式与非流式均支持；应用仅需修改 base_url 与 key。默认失败即关闭，检测在本地进程内运行，会话保管库支持单机内存或 Redis 共享。附带 pii-leak-benchmark 泄漏基准、chunk-invariance 分片不变性测试与 mcp-ssrf-check 工具。README 明示检测不完整，姓名检测需额外配置。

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

- 16 类内置模式检测加熵值秘密检测，支持自定义规则
- 流式响应中替身被跨事件拆分时仍可还原真实值
- 默认 FAIL_CLOSED：无法脱敏的请求不发出
- 内置 LiteLLM guardrail（1.106.0+），可接 Kubernetes/Helm 部署

## 适用场景

- 为对接 OpenAI 兼容接口的应用和 RAG 服务统一脱敏出站请求
- 让 Claude Code/Codex 等编码代理经代理运行而不暴露服务商密钥
- 自测所在网关是否在流式响应中泄漏个人信息
- 合规场景（SOC 2/HIPAA/GDPR 映射）中提供技术控制证据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: LLM-Shield-Proxy is a self-hosted, Apache 2.0 proxy for OpenAI-compatible APIs. It replaces the card
> L24: |**Works with**|OpenAI, Gemini, DeepSeek, Groq, Ollama and any OpenAI-compatible endpoint; built into LiteLLM as a 

## 星数曲线

```mermaid
xychart-beta
    title "ninadphalak/LLM-Shield-Proxy 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 16 --> 23
    line [17, 18, 19, 20, 19, 20, 21, 22, 22]
```

2026-11-21 17 → 2026-12-20 22（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c9a5e0287b2b` · [字段定义](../../DATASET.md)*
