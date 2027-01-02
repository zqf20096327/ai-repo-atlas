# Temikus/butter

⭐ 16 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Temikus/butter) · [官网](https://butterproxy.org/) · 个人维护

**为应用接入多家 AI 供应商的 OpenAI 兼容代理网关**

Go 编写的 AI 代理网关，部署在应用与 AI 供应商之间，提供统一的 OpenAI 兼容 API（chat/completions、embeddings、models）及 Anthropic Messages API。支持 12 家供应商的多路由、加权密钥轮换、故障转移与指数退避重试；通过 Extism/wazero 加载 WASM 插件沙箱，内置提示注入防护插件、限流、日志、Prometheus 指标与分布式追踪；支持配置热重载、应用级密钥的用量追踪与按密钥限流。需 Go 1.26+ 从源码构建或下载发布二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 OpenAI 兼容 API 接入 12 家供应商，支持优先级/轮询路由与故障转移
- WASM 插件沙箱（Extism/wazero，零 CGo），内置约 60 类提示注入模式防护插件
- 应用密钥（btr_ 前缀）实现按密钥用量追踪、限流、作用域与审计日志
- 配置热重载（mtime 轮询、原子切换）与响应缓存（LRU 或 Redis）

## 适用场景

- 为应用统一接入多家 LLM 供应商并做密钥管理与故障转移
- 在网关层拦截提示注入请求并记录审计日志
- 追踪各应用密钥的请求与 token 消耗
- 在负载均衡后按 IP 限流并配置可信代理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: A blazingly fast AI proxy gateway written in Go. Butter sits between your application and AI providers, offering a u
> L24: - **12 providers**: OpenAI, Anthropic, AWS Bedrock, Azure OpenAI, Gemini, Google Cloud Vertex AI, OpenRouter, Groq,

## 星数曲线

```mermaid
xychart-beta
    title "Temikus/butter 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ddc31a6db0f8` · [字段定义](../../DATASET.md)*
