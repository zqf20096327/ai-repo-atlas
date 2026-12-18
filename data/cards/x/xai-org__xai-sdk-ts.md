# xai-org/xai-sdk-ts

⭐ 93 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/xai-org/xai-sdk-ts) · [官网](https://www.npmjs.com/package/@xai-official/sdk) · 组织维护

**TypeScript 官方 SDK：让开发者从 TS 代码调用 Grok API**

xAI 官方的 TypeScript SDK，基于 REST API 提供带类型的 ESM 客户端，无运行时依赖。覆盖 Responses API、流式输出、结构化输出（支持 Zod/Valibot/ArkType 等 Standard Schema 校验）、function tools、图像输入、图像与视频生成、文件上传、批处理、语音合成与转录、多轮对话及用量与 HTTP 元数据访问。要求 Node.js 22.13+ 与 API key，默认阻止浏览器/Worker 使用以保护密钥。当前处于早期开发阶段，1.0 前接口可能变动。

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

- 流式输出与流式结构化输出（parsePartialJson 处理半成品 JSON）
- 函数工具调用循环与并行工具调用控制
- 多轮对话的 toInput() 传递与 responses.compact() 会话压缩
- 覆盖图像/视频生成、文件、批处理、语音 API

## 适用场景

- 在 Node.js 后端集成 Grok 模型的文本生成与推理能力
- 用 Zod 等校验器获取带类型的结构化模型输出
- 构建带 function calling 的 Agent 工具调用循环
- 实现语音合成、转录与图像生成功能

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5:  The official TypeScript SDK for the SpaceXSI API
> L18: Use Grok from TypeScript with a typed, ESM client built on the SpaceXSI REST API. The SDK has no runtime dependenci

## 星数曲线

```mermaid
xychart-beta
    title "xai-org/xai-sdk-ts 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-18"]
    y-axis "stars" 68 --> 95
    line [70, 73, 78, 80, 85, 89, 90, 91, 93, 93]
```

2026-11-19 70 → 2026-12-18 93（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `42de231a3b6b` · [字段定义](../../DATASET.md)*
