# moksh-m9u/Ki-Craft

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/moksh-m9u/Ki-Craft) · [官网](https://kicraft.vercel.app/) · 个人维护

**面向 KiCad 用户的 AI 数据手册问答工具：答案附图示出处**

与 KiCad 配套的开源 AI 辅助 PCB 设计工具包，当前阶段提供数据手册助手：从 PDF 的正文、表格与图形中回答问题，每个答案标注所依据的图示（[IMG1] 等引用）与文本块（[C1]），文档未记载时拒绝作答。机制上由视觉模型为 PDF 各节生成文本摘要，摘要嵌入检索（混合搜索），原始文本、表格与图示一并存储供生成。提供 FastAPI 后端与 Next.js 网站，Postgres+pgvector 单库存储，带 82 题评测集。安装与 Docker 说明在 CONTRIBUTING.md 中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 答案基于数据手册正文、表格与图形生成，并附图示引用
- 混合搜索使评测正确率从 62% 提升至 79%
- 可更换模型：Gemini 默认，支持 OpenAI、Groq、Hugging Face 自带 key
- PDF 摄入可使用托管视觉模型或 Mac 本地运行的模型

## 适用场景

- 查询稳压器、定时器等器件的引脚功能、公式与推荐布局
- 硬件工程师核对设计参数并追溯原始图示
- 学生和创客学习阅读数据手册
- 寻找可自托管的开源 AI EDA 工具的团队

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: It starts where every design starts: the datasheet. Today it answers questions about datasheets and application note
> L36: Phase 1 so far: a cleaned-up, explainable codebase, an API with streaming answers and labelled figure citations, a 
> L43: - **Brings your own model.** Gemini by default; any model from Gemini, OpenAI, Groq or Hugging Face with your own k

## 星数曲线

```mermaid
xychart-beta
    title "moksh-m9u/Ki-Craft 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-25"]
    y-axis "stars" 9 --> 19
    line [10, 11, 17, 18, 18]
```

2026-12-05 10 → 2026-12-25 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `83c691630b3c` · [字段定义](../../DATASET.md)*
