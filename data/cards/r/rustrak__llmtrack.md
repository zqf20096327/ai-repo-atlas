# rustrak/llmtrack

⭐ 16 · Rust · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/rustrak/llmtrack) · 个人维护

**自托管 Rust LLM 网关：虚拟密钥、预算与团队用量追踪**

用 Rust 实现的自托管 LLM 网关，让任意 OpenAI SDK 指向它，通过为每个团队/成员分发虚拟密钥来统一管理与计费。支持 OpenAI、Anthropic 两套 API 协议，前置代理多家服务商；密钥集中加密存储，请求实时计价（含缓存读写、推理 token、长上下文分档），用量按模型/团队/密钥/人/客户拆分统计并可导出 CSV；路由器支持加权多部署、重试、冷却与回退。默认 SQLite，单个容器即可运行；兼容 LiteLLM 代理的客户端与响应头。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 前置 OpenAI、Azure、Anthropic、Gemini、Ollama 等服务商
- 虚拟密钥体系：限额、预算、模型白名单、封禁与吊销，按日/周/月重置
- LiteLLM 兼容：读取 x-litellm-* 头与 router_settings，价格表每日同步
- 性能页记录延迟、首 token 时间、tokens/s 与并发，日志默认不存提示词

## 适用场景

- 多团队共享 LLM 时追踪每队的花费与用量
- 用虚拟密钥替代散落在各 .env 的服务商密钥并随时吊销
- 从 LiteLLM proxy 迁移而客户端无需改动
- 为模型配置多部署故障转移与回退路由

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L14: llmtrack is a self-hosted LLM gateway. Point any OpenAI SDK at it, hand each
> L19: any OpenAI-compatible server, translating where the dialects differ. It is one
> L121: tokens-per-minute limits, a list of models it may call and an expiry date. Keys

## 星数曲线

```mermaid
xychart-beta
    title "rustrak/llmtrack 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-22", "2026-12-28"]
    y-axis "stars" 6 --> 17
    line [7, 10, 11, 12, 13, 15, 16, 16]
```

2026-11-20 7 → 2026-12-28 16（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `60f26edace3a` · [字段定义](../../DATASET.md)*
