# mnfst/manifest

⭐ 7,737 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mnfst/manifest) · [官网](https://manifest.build) · 组织维护

**面向 AI agent 和应用的开源 LLM 网关，统一接入多模型**

开源 LLM 网关，将 API key、订阅与本地模型接入统一的 OpenAI 兼容端点，按请求路由到对应模型。提供成功与错误请求的全量日志、按标签拆分费用与预算上限、成本追踪与通知限额、请求失败时跨模型回退。提供 34 个内置 provider 连接和 17 种订阅接入方式，支持自定义 OpenAI/Anthropic 兼容端点。通过 Docker 镜像自托管（免费），另有 $19/月的 Manifest Cloud；旧的 npm 自托管路径不再支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 OpenAI 兼容端点路由 API key、订阅与本地模型
- 成本追踪、按标签预算与限额通知
- 请求失败时的跨模型回退机制
- 34 个内置 provider 连接，含 Ollama/LM Studio/llama.cpp 本地接入

## 适用场景

- 为多个 AI 应用集中管理各家模型 API key 和订阅
- 追踪并拆分团队各项目、各客户端的模型开销
- 在本地运行模型并通过同一端点供 agent 调用

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L30: Manifest is an open-source LLM gateway for AI agents and apps. Connect your API keys, subscriptions, and local mode
> L72: Manifest connects to **700+ models through 34 built-in provider connections** plus any custom OpenAI/Anthropic-comp


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c3168a31d9f6` · [字段定义](../../DATASET.md)*
