# Xiang-CH/zhipu-ai-provider

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Xiang-CH/zhipu-ai-provider) · [官网](https://www.npmjs.com/package/zhipu-ai-provider) · 个人维护

**让 Vercel AI SDK 应用接入智谱 GLM 系列模型的社区 provider**

为 Vercel AI SDK 提供的智谱（Z.AI）社区 provider，支持 AI SDK 7 与 ProviderV4 自定义 provider 契约，覆盖 bigmodel.cn 与 z.ai 两个端点。提供文本生成、流式输出、embedding、图像生成、工具调用、视觉与推理能力的接入，可通过 createZhipu 自定义 baseURL/apiKey/headers，并支持 reasoningEffort 推理力度控制。限制：仅支持函数工具，不支持 provider-defined 工具；z.ai 端点不提供 embedding；视频/音频/OCR 模型未支持。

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

- 支持 AI SDK 7 与 LanguageModelV4/EmbeddingModelV4/ImageModelV4 契约
- 覆盖 bigmodel.cn 与 z.ai 双端点（zhipu/zai 两个实例）
- 支持文本生成、流式、embedding、图像生成、工具调用、视觉与推理
- reasoningEffort 对任意模型 ID 转发，未来模型无需更新 provider

## 适用场景

- 在 Vercel AI 应用中直接调用智谱 GLM 系列语言模型
- 通过 AI SDK 统一接口使用智谱 embedding 与图像生成
- 需要控制 GLM-5.2 等模型推理力度的应用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: This is a Zhipu (Z.ai) provider for the Vercel AI SDK. It supports AI SDK 7 and the `ProviderV4` custom-provider con
> L22: You can import the default provider instance `zhipu` from `zhipu-ai-provider` (This automatically reads the API key

## 星数曲线

```mermaid
xychart-beta
    title "Xiang-CH/zhipu-ai-provider 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-30 20 → 2026-12-29 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `95cbd487bb4a` · [字段定义](../../DATASET.md)*
