# BobTorabi/llm-job-skills-ontology

⭐ 3 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/BobTorabi/llm-job-skills-ontology) · 个人维护

**从招聘文本抽取技能的微调 8B 模型与教程**

作者 PhD 项目，分 9 章逐步讲解构建流程：LLM 从招聘信息抽取技能、熟练度与原文证据（严格 JSON schema），嵌入+LLM 链接到 ESCO 分类，聚合成行业技能图；再用教师 LLM 标注经 QLoRA 蒸馏到 Llama-3.1-8B 本地模型，无需后续 API 成本；另提供 6 层无人工评分的评测设计。数据因招聘网站条款不可再分发，仓库示例全部为合成数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Llama-3.1-8B QLoRA 蒸馏的本地技能抽取引擎，无 API 成本
- 教师 LLM 标注 → 学生蒸馏流程与严格 JSON schema + 原文证据引用
- 嵌入召回 + 廉价 LLM 判定的 ESCO 链接，输出角色×行业技能图
- 无人工评分的 6 层评测设计（校准 LLM judge、位置交换成对评审）

## 适用场景

- 把招聘 JD 批量转成结构化技能与熟练度数据
- 构建按角色与行业组织的技能图谱/本体
- 学习 LLM 抽取管线与蒸馏微调的完整流程
- HR 分析中挖掘静态分类体系未覆盖的新兴技能

## 场景标签

`模型评测` `教程课程` `微调` · 领域:评测与运维

## 证据(README 行号)

> L12: > **What this is.** I built this as part of my PhD in IT Management. It is a **Skill-Extraction Engine**: a small, 
> L43: `Python` · `pandas` · `SQL Server` · `OpenAI SDK on Azure AI Foundry` (GPT-5.4-mini as teacher, Batch API, embeddin

## 星数曲线

```mermaid
xychart-beta
    title "BobTorabi/llm-job-skills-ontology 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `34ee28b3c828` · [字段定义](../../DATASET.md)*
