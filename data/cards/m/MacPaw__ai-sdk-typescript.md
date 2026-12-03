# MacPaw/ai-sdk-typescript

⭐ 58 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/MacPaw/ai-sdk-typescript) · 组织维护

**MacPaw AI Gateway 的 TypeScript 客户端 SDK：统一接入网关模型能力**

MacPaw 官方发布的 TypeScript SDK，定位为 Vercel AI SDK 的扩展层，为 MacPaw AI Gateway 提供接入构造：OpenAI 兼容 provider 工厂、可复用的 fetch 桥接（含认证、401 重试、429/5xx 指数退避、中间件链、错误归一化），以及视频生成、语音列表、文本转语音、语音转文字、网页搜索、决策问答、额度余额查询等专用客户端。核心生成 API 留在上游 ai 与 @ai-sdk/* 包中，本包不包装上游 UI/hooks；另提供 NestJS 模块入口。通过 npm/pnpm 安装，ESM+CJS 双格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 createAIGatewayProvider/createGatewayProvider 等网关 provider 工厂与 createGatewayFetch 原始 HTTP 桥接
- 专用客户端覆盖视频生成、TTS、语音转写、网页搜索、决策问答与额度余额查询
- 内置认证刷新、指数退避重试、中间件链与类型化错误（AIGatewayError/ErrorCode）
- 提供 NestJS 入口（AIGatewayModule/注入器/异常过滤器），ESM+CJS 可 tree-shake

## 适用场景

- 在 Node.js 或浏览器项目中通过 MacPaw AI Gateway 调用文本、图像、音频、视频等 AI 能力
- 在 NestJS 服务中以模块方式接入网关并统一错误处理
- 需要统一认证、重试与中间件的 OpenAI 兼容 API 客户端

## 场景标签

`语音合成` `视频生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L9: Thin **Vercel AI SDK** extension for **MacPaw AI Gateway**: OpenAI-compatible providers (`createAIGatewayProvider`, 
> L11: Core generation APIs stay on upstream **`ai`** and **`@ai-sdk/*`**. This package only adds Gateway-specific constru
> L19: |`@macpaw/ai-sdk/nestjs`|`AIGatewayModule`, `@InjectAIGateway()`, `AIGatewayExceptionFilter`|

## 星数曲线

```mermaid
xychart-beta
    title "MacPaw/ai-sdk-typescript 星数(近 2 点)"
    x-axis ["2026-10-31", "2026-12-03"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-10-31 58 → 2026-12-03 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4ff4c5e2ea72` · [字段定义](../../DATASET.md)*
