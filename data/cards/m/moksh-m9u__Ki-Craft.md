# moksh-m9u/Ki-Craft

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/moksh-m9u/Ki-Craft) · [官网](https://kicraft.vercel.app/) · 个人维护

**面向 KiCad 用户的 AI 辅助 PCB 设计工具包，从数据手册问答起步**

与 KiCad 配套使用的开源 AI 辅助 PCB 设计/EDA 工具包，当前处于第一阶段（进度 50%）：对数据手册与应用笔记做检索增强问答，答案同时取自文本、表格和图示，并给出 [IMG]/[C] 标注的图示引用；无据可查时拒绝作答。技术栈为 Python/FastAPI/LangChain/Postgres(pgvector)/Next.js，模型可自带密钥。后续规划 KiCad 原理图审查与设计 Agent 两个阶段，尚未实现。提供托管演示站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于文本、表格与图示的多模态 RAG 问答，答案附图示与片段引用
- 自带 82 题评测集，混合检索使正确率从 62% 升至 79%
- 支持 Gemini、OpenAI、Groq、Hugging Face 多家模型自带密钥接入
- PDF 摄入可走托管视觉模型或本地 Mac 运行的模型

## 适用场景

- 查询元器件数据手册中的引脚、电压公式、推荐布局并核对原图
- 硬件工程师审查设计时从手册原文获取依据
- 学生和创客学习阅读数据手册
- 寻找可自托管的开放式 AI EDA 工具的团队

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: It starts where every design starts: the datasheet. Today it answers questions about datasheets and application note
> L38: - **Answers from text, tables and figures.** The model gets each relevant section's original text, its tables and i

## 星数曲线

```mermaid
xychart-beta
    title "moksh-m9u/Ki-Craft 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-24"]
    y-axis "stars" 9 --> 19
    line [10, 11, 17, 18, 18]
```

2026-12-05 10 → 2026-12-24 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c9c226c8df29` · [字段定义](../../DATASET.md)*
