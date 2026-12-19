# AI-Prompt-Development/rag-prompt-templates

⭐ 22 · 推送 2026-12-02 · [GitHub](https://github.com/AI-Prompt-Development/rag-prompt-templates) · [官网](https://AI-Prompt-Development.github.io/rag-prompt-templates) · 个人维护

**面向 RAG 系统开发者的提示词模板集合**

收集面向检索增强生成系统的提示词模板，包含基础、多文档、对话式、严格防幻觉、带置信度评分五种核心模板，并附反模式清单（缺上下文限定、缺兜底指令、无引用要求等问题的修复方法）。以 Markdown 文本形式提供，MIT 许可，README 提供八种语言的 RAG 概念说明，无安装与运行步骤，模板以文本片段形式复制使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种核心 RAG 提示词模板（基础/多文档/对话/严格防幻觉/置信度评分）
- 反模式对照表：问题、成因与修复方法
- 基于检索文档回答与引用来源的约束性指令设计
- 多语言 RAG 概念说明

## 适用场景

- 为文档问答系统挑选防幻觉提示词模板
- 排查 RAG 回答偏离检索内容的原因并对照反模式表修复
- 需要模型对回答给出置信度评分时参考相应模板

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L6: **Production-ready prompt templates for Retrieval-Augmented Generation systems.**
> L25: ## Core Templates

## 星数曲线

```mermaid
xychart-beta
    title "AI-Prompt-Development/rag-prompt-templates 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 10 --> 23
    line [11, 12, 14, 22, 22]
```

2026-12-04 11 → 2026-12-19 22（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f90ae0bccfb4` · [字段定义](../../DATASET.md)*
