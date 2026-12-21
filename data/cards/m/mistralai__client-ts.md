# mistralai/client-ts

⭐ 163 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/mistralai/client-ts) · 组织维护

**Mistral AI 平台的 TypeScript 客户端 SDK**

Mistral AI 平台官方 TypeScript SDK，封装 Chat Completion 与 Embeddings API。覆盖 Agents（含音频 Agent）、语音/转写、批量任务、文件上传、对话管理、文档库与可观测性（数据集、评测、日志、Span、Trace）等资源操作。通过 npm/pnpm/bun/yarn 安装，仅以 ESM 形式发布；支持按请求 Header、构造函数参数、服务账号令牌文件及环境变量四种顺序解析 API 凭据。需持有 Mistral API Key 并使用 La Plateforme 账号。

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

- 封装 Chat Completion、Embeddings 与 Agents API
- 覆盖 Audio（语音合成/转写）、Batch、Conversations、Libraries、Observability 等资源
- 四种凭据解析顺序，服务账号令牌文件支持每次请求重读以轮换
- 仅发布为 ES Module（ESM），CommonJS 需动态 import

## 适用场景

- 在 Node/TS 应用中调用 Mistral 聊天与嵌入模型
- 构建基于 Mistral Agents 的对话或语音应用
- 接入 Mistral 的批量任务与文档库（RAG）接口
- 对 Mistral 平台调用做评测、日志与 Trace 观测

## 场景标签

 · 领域:LLM 基础设施/客户端 SDK

## 证据(README 行号)

> L1: # Mistral Typescript Client
> L5: Mistral AI API: Our Chat Completion and Embeddings APIs specification. Create your account on La Plateforme to get a
> L130: * complete - Agents Completion

## 星数曲线

```mermaid
xychart-beta
    title "mistralai/client-ts 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-29", "2026-12-04", "2026-12-21"]
    y-axis "stars" 160 --> 165
    line [161, 162, 164, 163, 163]
```

2026-11-22 161 → 2026-12-21 163（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `96233204d106` · [字段定义](../../DATASET.md)*
