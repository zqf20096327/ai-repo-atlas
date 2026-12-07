# xai-org/xai-sdk-ts

⭐ 91 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/xai-org/xai-sdk-ts) · [官网](https://www.npmjs.com/package/@xai-official/sdk) · 组织维护

**TypeScript 开发者接入 xAI API 的官方 SDK**

面向 TypeScript/Node.js 开发者的官方 SDK，基于 REST API 提供带类型的 ESM 客户端，无运行时依赖。覆盖 Responses API、流式输出、结构化输出（支持 Zod/Valibot/ArkType 等 Standard Schema 校验）、函数工具调用、图像输入、图像与视频生成、文件上传、批处理、语音合成与转录、多轮对话（含 toInput/compact 压缩）以及用量与 HTTP 元数据访问。默认阻止浏览器端使用以保护 API key。要求 Node.js 22.13+、ESM 项目。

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

- 流式事件（text/reasoning/json/tool_call 等）与流式结构化输出
- toJson() 支持标准模式校验器一步校验与类型化
- 函数工具调用循环、服务端工具事件与对话压缩 responses.compact()
- 图像/视频生成、文件上传、批处理、语音合成与转录

## 适用场景

- 在 Node.js 后端接入 Grok 模型生成文本与结构化数据
- 构建带函数工具调用的 agent 应用
- 处理图像输入、生成图像视频或调用语音 API

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5:  The official TypeScript SDK for the SpaceXSI API
> L18: Use Grok from TypeScript with a typed, ESM client built on the SpaceXSI REST API. The SDK has no runtime dependenci

## 星数曲线

```mermaid
xychart-beta
    title "xai-org/xai-sdk-ts 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-12", "2026-11-14", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 66 --> 93
    line [68, 69, 70, 73, 78, 80, 85, 89, 90, 91, 91]
```

2026-11-07 68 → 2026-12-07 91（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4c757274bb3a` · [字段定义](../../DATASET.md)*
