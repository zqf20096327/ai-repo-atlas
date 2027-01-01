# Ahoo-Wang/fetcher

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Ahoo-Wang/fetcher) · [官网](https://fetcher.ahoo.me/) · 个人维护 · 中文 README

**面向现代 Web 开发的 TypeScript HTTP 客户端生态，支持 LLM 流式 API**

基于平台原生 fetch API 构建的 TypeScript HTTP 客户端生态，提供类型化请求、拦截器、超时与流式支持；按需引入 React hooks、OpenAPI 类型、事件流、存储等包。其中 @ahoo-wang/fetcher-openai 包支持 OpenAI Chat Completions 调用。核心包通过 npm/pnpm 安装，要求 Node.js 18.20.8 或更新版本；部分包已迁移至 Wow 与 CoSec 仓库，fetcher 5.x 分支继续接收修复。采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于原生 fetch API，提供拦截器、超时与流式请求
- 按职责拆分的可选包（decorator/eventbus/eventstream/openai/openapi/react/storage）
- @ahoo-wang/fetcher-openai 包支持 OpenAI Chat Completions
- 提供包级 agent Skills 与文档、Storybook

## 适用场景

- 在 TypeScript 前端/Node 项目中做类型化 HTTP 请求
- 以 SSE 流式方式调用 OpenAI Chat Completions 接口
- 从 OpenAPI 规范生成 TypeScript 类型
- 在 React 应用中以 hooks 形式发起请求

## 场景标签

 · 领域:Web 开发/HTTP 客户端

## 证据(README 行号)

> L17: Fetcher is a TypeScript HTTP-client ecosystem built around the platform
> L47: |OpenAI Chat Completions|`@ahoo-wang/fetcher-openai`|

## 星数曲线

```mermaid
xychart-beta
    title "Ahoo-Wang/fetcher 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e98373c336e6` · [字段定义](../../DATASET.md)*
