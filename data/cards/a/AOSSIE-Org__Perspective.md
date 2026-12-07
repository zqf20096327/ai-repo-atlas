# AOSSIE-Org/Perspective

⭐ 61 · TypeScript · MIT · 推送 2026-11-02 · [GitHub](https://github.com/AOSSIE-Org/Perspective) · [官网](https://perspective-aossie.vercel.app/) · 组织维护

**为新闻与社媒内容生成可信来源反叙事的 AI 工具**

面向新闻、博客与社媒内容的应用：后端分析文章识别主导叙事，用 LLM 与 LangChain/Langgraph 工作流生成反论与替代视角，结合向量数据库检索、链式事实分析与 Google 自定义搜索更新事实。前端为 Next.js 界面，实时展示内容与反叙事及聊天。部署需配置 HuggingFace、Groq、Pinecone 与搜索 API key；前端可静态导出至 GitHub Pages，后端部署于 Hugging Face Spaces。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分析内容识别主导叙事并即时生成反论观点
- LangChain/Langgraph 工作流编排与链式推理提示
- 向量数据库语义检索与实时事实更新
- 前后端测试覆盖率门槛 90%，CI 强制执行

## 适用场景

- 阅读新闻时获取可信来源的反向叙事以核对报道
- 分析文章中的偏见与遗漏视角
- 面向议题的事实核查与论点拆解

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L15: Perspective-AI is designed to combat the echo chambers created by personalized content algorithms. It actively cura
> L31: - **LLM Service**: Leverages large language models (e.g., OpenAI, custom models) to generate detailed counterargume
> L32: - **LangChain & Langgraph**: Frameworks to manage chains of reasoning and workflow orchestration for coherent narra

## 星数曲线

```mermaid
xychart-beta
    title "AOSSIE-Org/Perspective 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-18", "2026-11-19", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-07"]
    y-axis "stars" 54 --> 62
    line [55, 56, 57, 58, 59, 60, 61, 61]
```

2026-11-07 55 → 2026-12-07 61（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8a7731f2ab61` · [字段定义](../../DATASET.md)*
