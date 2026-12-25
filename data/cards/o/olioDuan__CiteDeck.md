# olioDuan/CiteDeck

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/olioDuan/CiteDeck) · 个人维护 · 中文 README

**本地 RAG 引擎：对 PDF 幻灯片问答并标注出处页码**

CiteDeck 对文件夹中的 PDF 幻灯片建立索引（每张幻灯片一个 chunk），用本地 LLM 回答问题，要求每句回答附形如 (Lec 02, Slide 3) 的引用，并校验引用是否在送给模型的片段范围内、展示被引幻灯片。附加机制：基于同一材料生成选择题（可关闭以减半 LLM 调用）、Recall@K 检索评测、嵌入 PCA 二维可视化。全部在本机运行，默认嵌入模型仅支持英文，扫描版幻灯片需先 OCR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 幻灯片级引用校验，警示模型引用其未见过的片段
- 主动回忆式选择题生成，可配置开关
- citedeck eval 输出 Recall@K 与 MRR 检索评测
- FAISS 检索 + Ollama 本地推理，幻灯片与问题不出本机

## 适用场景

- 对课程讲义幻灯片提问并核验出处页码
- 根据幻灯片内容自动生成自测选择题
- 用标注问题集评估自己幻灯片库的检索质量

## 场景标签

`RAG` `文档问答` `模型评测` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L13: CiteDeck indexes a folder of PDF slides and answers questions about them with a local LLM.
> L24: Everything runs on your machine: Ollama for the LLM, `all-MiniLM-L6-v2`

## 星数曲线

```mermaid
xychart-beta
    title "olioDuan/CiteDeck 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-25"]
    y-axis "stars" 82 --> 84
    line [83, 83]
```

2026-12-10 83 → 2026-12-25 83（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `782588b1027f` · [字段定义](../../DATASET.md)*
