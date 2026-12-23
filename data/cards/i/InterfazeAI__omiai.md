# InterfazeAI/omiai

⭐ 124 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/InterfazeAI/omiai) · 组织维护

**面向 TypeScript 开发者的 AI SDK：按提示自动选择模型**

一个基于 TypeScript 的 AI SDK，内置一组精选模型，根据提示内容自动选择并串联模型，内置推理（o3-mini、DeepSeek r1）、工具调用（图像生成、OCR、STT 等）、实时联网搜索与多模态输入输出（PDF、图像、音频、CSV、JSON 等）。编排基于 Vercel 的 AI SDK，工具与嵌入由 JigsawStack 提供。使用前需为所用 LLM 提供商配置全部 API key；多 LLM 并行模式会显著增加成本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 根据提示自动选择模型并自动串联复杂任务
- 内置推理可自动触发、强制开启或永久关闭
- 多模态支持：PDF、图像、文件、音频、CSV、JSON 及嵌入模型
- Multi-LLM 模式跨约 5-6 个模型并行运行并合并结果

## 适用场景

- 不想手动选型，按提示自动分派给合适模型
- 需要在同一接口里混合文本生成、图像生成与 OCR 等工具
- 对提示做多模型交叉校验以合并结果
- 生成时自动决定是否联网检索与推理

## 场景标签

`多模态` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: OmiAI is an opinionated AI SDK for Typescript that auto-picks the best model from a suite of curated models dependin
> L19: Powered by Vercel's AI SDK for orchestration & JigsawStack for tools and embeddings.
> L41: You'll have to set up all API keys for the LLM providers used in the SDK. Check out the `.env.example` file for all

## 星数曲线

```mermaid
xychart-beta
    title "InterfazeAI/omiai 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 123 --> 125
    line [124, 124]
```

2026-12-18 124 → 2026-12-23 124（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `28ef20bb6b8d` · [字段定义](../../DATASET.md)*
