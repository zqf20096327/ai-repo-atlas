# xai-org/xai-sdk-ts

⭐ 91 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/xai-org/xai-sdk-ts) · [官网](https://www.npmjs.com/package/@xai-official/sdk) · 组织维护

**为 TypeScript 开发者提供的官方 SpaceXSI API SDK**

基于 SpaceXSI REST API 构建的类型化 ESM 客户端，无运行时依赖。覆盖 Responses API、图像/视频生成、文件上传、批处理、语音合成与转录、多轮对话、tokenization 及用量查询。提供流式事件（文本/推理/工具调用/引用/结构化输出）、JSON Schema 结构化输出与流式部分解析、函数工具循环执行、对话压缩等机制。默认阻止浏览器与 Worker 使用以保护 API key。标注 Experimental，接口在 1.0 前可能变更。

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

- 流式事件模型：text/reasoning/tool_call/json/citation 等类型化事件
- 结构化输出支持 Zod/Valibot/ArkType/Effect Schema 校验
- parsePartialJson() 处理流式中途截断的 JSON
- responses.compact() 将长对话压缩为单个加密项

## 适用场景

- 在 Node.js 服务端调用 Grok 模型生成文本
- 构建带流式结构化输出的 LLM 应用界面
- 实现模型调用外部函数的工具循环
- 为长对话压缩 token 用量

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5:  The official TypeScript SDK for the SpaceXSI API
> L18: Use Grok from TypeScript with a typed, ESM client built on the SpaceXSI REST API. The SDK has no runtime dependenci

## 星数曲线

```mermaid
xychart-beta
    title "xai-org/xai-sdk-ts 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-12", "2026-11-14", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 66 --> 93
    line [68, 69, 70, 73, 78, 80, 85, 89, 90, 91]
```

2026-11-02 68 → 2026-12-05 91（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `de51ca2caaf6` · [字段定义](../../DATASET.md)*
