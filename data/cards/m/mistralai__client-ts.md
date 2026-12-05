# mistralai/client-ts

⭐ 163 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/mistralai/client-ts) · 组织维护

**Mistral AI 平台的官方 TypeScript SDK 客户端库**

Mistral AI 官方发布的 TypeScript SDK，封装其 Chat Completion 与 Embeddings API。覆盖 Agents、音频（语音/转录/会话）、批处理、文件上传、对话、库文档管理、Observability（数据集/评测/日志/追踪）与 Prompt 管理等资源。支持 npm/pnpm/bun/yarn 安装，仅以 ESM 形式发布（CommonJS 需动态 import）。需在 La Plateforme 注册账号获取 API key，支持环境变量与服务账号 token 两种凭据方式，并提供 GCP、Azure 专属 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 Chat Completion、Embeddings、Agents、音频转录等 Mistral AI API
- 支持环境变量、构造函数参数与服务账号 token 文件多种凭据解析顺序
- npm/pnpm/bun/yarn 四种包管理器安装，ESM-only 发布
- 包含 Observability 数据集、评测、日志、追踪等管理接口

## 适用场景

- 在 TypeScript/Node 应用中调用 Mistral 模型生成对话与嵌入向量
- 通过 SDK 管理音频转录与语音 Agent
- 接入 Mistral 平台的评测与可观测性数据采集

## 场景标签

 · 领域:LLM 基础设施/API客户端

## 证据(README 行号)

> L1: # Mistral Typescript Client
> L5: Mistral AI API: Our Chat Completion and Embeddings APIs specification. Create your account on La Plateforme to get a
> L124: ## Available Resources and Operations

## 星数曲线

```mermaid
xychart-beta
    title "mistralai/client-ts 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-23", "2026-11-29", "2026-12-04", "2026-12-05"]
    y-axis "stars" 157 --> 165
    line [160, 158, 162, 161, 162, 164, 163, 163]
```

2026-11-02 160 → 2026-12-05 163（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fc543b04faef` · [字段定义](../../DATASET.md)*
