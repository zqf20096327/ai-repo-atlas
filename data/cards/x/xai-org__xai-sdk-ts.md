# xai-org/xai-sdk-ts

⭐ 98 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/xai-org/xai-sdk-ts) · [官网](https://www.npmjs.com/package/@grok/sdk) · 组织维护

**Grok/SpaceXSI API 的官方 TypeScript SDK：在 Node 中调用模型能力**

面向 ESM/Node（22.13+）项目的官方 API 客户端，覆盖 Responses API、图像与视频生成、文件上传、批处理、语音合成与转录、tokenization 及用量查询等。提供流式事件、结构化输出（支持 Zod/Valibot/ArkType/Effect 校验）、函数工具与工具调用循环、多轮对话与长对话压缩等机制。README 标注为实验阶段（1.0 前接口可能变动），阻止浏览器/Worker 使用以保护服务端 API key；旧包 @xai-official/sdk 已弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 零运行时依赖的 ESM 客户端，支持流式与结构化输出
- 函数工具与工具调用循环，区分 client/server tool call
- 图像/视频生成、文件、批处理、语音合成与转录
- 多轮对话 toInput() 与 responses.compact() 压缩机制

## 适用场景

- 在 Node 服务端集成 Grok 模型的文本/图像生成能力
- 构建带函数工具调用的 Agent 流程
- 实现流式输出 UI 与逐步解析的结构化 JSON 内容

## 场景标签

 · 领域:LLM 基础设施/API 客户端

## 证据(README 行号)

> L5:  The official TypeScript SDK for the SpaceXSI API
> L18: Use Grok from TypeScript with a typed, ESM client built on the SpaceXSI REST API. The SDK has no runtime dependenci
> L20: > **Experimental.** This SDK is in early development. It currently covers the Responses API, image and video genera

## 星数曲线

```mermaid
xychart-beta
    title "xai-org/xai-sdk-ts 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 68 --> 100
    line [70, 73, 78, 80, 85, 89, 90, 91, 93, 95, 97, 98, 98]
```

2026-11-26 70 → 2026-12-25 98（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `937ee448cbf7` · [字段定义](../../DATASET.md)*
