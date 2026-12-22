# AOSSIE-Org/Perspective

⭐ 63 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/AOSSIE-Org/Perspective) · [官网](https://perspective-aossie.vercel.app/) · 组织维护

**分析新闻或社媒内容并从可信来源生成反向叙事的 AI 应用**

面向阅读新闻、博客与社媒内容的用户：后端 Content Analyzer 识别文章主导叙事，LangChain/LangGraph 编排 LLM（Groq API）生成反方观点与推理链，结合向量数据库语义检索与 Google 自定义搜索提供实时事实。前端为 Next.js 静态导出，部署到 GitHub Pages；FastAPI 后端部署于 Hugging Face Spaces。运行需配置 Groq、Pinecone 与搜索 API key，前后端测试覆盖率门槛为 90%。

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

- 识别主导叙事并生成反方观点与推理链（chain-of-thought）
- LangChain/LangGraph 编排推理工作流，向量数据库存储语义嵌入
- 集成 Google 自定义搜索持续拉取最新事实
- 前端支持英文与印地文国际化

## 适用场景

- 阅读新闻时获取来自可信来源的对立视角
- 对社交媒体帖子的叙事做偏差分析
- 查找与当前观点相反的完整事实链

## 场景标签

`语义搜索` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L15: Perspective-AI is designed to combat the echo chambers created by personalized content algorithms. It actively cura
> L31: - **LLM Service**: Leverages large language models (e.g., OpenAI, custom models) to generate detailed counterargume
> L32: - **LangChain & Langgraph**: Frameworks to manage chains of reasoning and workflow orchestration for coherent narra

## 星数曲线

```mermaid
xychart-beta
    title "AOSSIE-Org/Perspective 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-17", "2026-12-21", "2026-12-22"]
    y-axis "stars" 57 --> 64
    line [58, 59, 60, 61, 62, 63, 63]
```

2026-11-23 58 → 2026-12-22 63（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a722ed1d4433` · [字段定义](../../DATASET.md)*
