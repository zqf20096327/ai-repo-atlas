# GeneralSubhra/variant-analysis-evo2

⭐ 39 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/GeneralSubhra/variant-analysis-evo2) · 个人维护

**面向研究者：单个 DNA 变异多证据整合与 3D 蛋白结构报告**

用户输入单个核苷酸变异后，Google ADK + Gemini 构建的 agent 依次调用四个工具：Ensembl VEP 做蛋白映射、Evo2（部署在 Modal GPU 上）做致病性打分、NCBI ClinVar 检索临床分类、AlphaFold DB 与 AlphaMissense 提供结构与错义效应证据，生成汇总报告并在 Next.js 前端交互式展示 3D 结构，完整工具调用轨迹随报告返回。声明为研究原型，非临床诊断工具；仅支持单核苷酸变异，Evo2 阈值仅在 BRCA1 上校准，hg19 变异无结构步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Google ADK + Gemini agent 调用 VEP/Evo2/ClinVar/AlphaFold 四类证据工具
- Evo2 delta-likelihood 致病/良性判定，运行于 Modal 上的 NVIDIA H100
- 交互式 3D 蛋白结构（pLDDT 着色）并高亮变异残基
- 内置 ClinVar 300 变异基准套件（AUROC/AUPRC，BRCA1 阈值外基因作 held-out）

## 适用场景

- 输入一个 BRCA1 变异查看多来源证据是否一致
- 对 ClinVar 收录变异做 Evo2 打分并与临床分类对比
- 在浏览器中查看变异位点的 AlphaFold 结构与置信度
- 复现基准评测以检验打分阈值在其他基因上的表现

## 场景标签

`科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: An AI agent that investigates a single DNA variant with **Evo2**, **ClinVar**, **Ensembl VEP**, **AlphaFold** and **
> L27: You enter one DNA variant. An agent built with **Google ADK** and **Gemini** then:
> L30: 2. scores the DNA change with **Evo2**, a genomic language model running on a GPU,

## 星数曲线

```mermaid
xychart-beta
    title "GeneralSubhra/variant-analysis-evo2 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 20 --> 40
    line [21, 26, 28, 34, 36, 39, 39]
```

2026-11-21 21 → 2026-12-20 39（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5d7a3694a950` · [字段定义](../../DATASET.md)*
