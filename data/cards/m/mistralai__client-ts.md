# mistralai/client-ts

⭐ 163 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/mistralai/client-ts) · 组织维护

**Mistral AI 平台的 TypeScript 客户端 SDK**

Mistral AI 平台的官方 TypeScript SDK，覆盖 Chat Completion 与 Embeddings API，并暴露 Agents、Audio（语音合成/转写/会话）、Batch、Conversations、Libraries、Connectors、SearchIndexes 及 Observability（数据集/评测/日志/Span）等资源操作。通过 npm/pnpm/bun/yarn 安装，仅以 ESM 发布；支持环境变量、服务账号令牌文件、构造参数与逐请求 header 四级凭据解析。使用需在 La Plateforme 注册获取 API key。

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

- 提供 Chat Completion、Embeddings、Agents、Audio 转写/语音等 API 的 TypeScript 封装
- 支持四级凭据解析：请求 header > 构造参数 > 服务账号令牌文件 > 环境变量，令牌文件每次请求重读以支持轮换
- npm/pnpm/bun/yarn 四种包管理器安装，仅发布 ESM 格式
- 包含 Observability 数据集、评测流水线、日志与 Span 查询接口

## 适用场景

- 在 Node.js/TypeScript 应用中调用 Mistral 聊天与嵌入模型
- 为应用构建基于 Mistral Agents 的对话与语音交互功能
- 通过 SDK 管理 Mistral 平台上的文档库、检索索引与批处理任务

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L1: # Mistral Typescript Client
> L5: Mistral AI API: Our Chat Completion and Embeddings APIs specification. Create your account on La Plateforme to get a
> L124: ## Available Resources and Operations

## 星数曲线

```mermaid
xychart-beta
    title "mistralai/client-ts 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-04", "2026-12-23"]
    y-axis "stars" 161 --> 165
    line [162, 164, 163, 163]
```

2026-11-24 162 → 2026-12-23 163（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a2d35ddf7383` · [字段定义](../../DATASET.md)*
