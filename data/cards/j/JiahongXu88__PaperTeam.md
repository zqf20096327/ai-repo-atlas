# JiahongXu88/PaperTeam

⭐ 78 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/JiahongXu88/PaperTeam) · 个人维护 · 中文 README

**自托管学术论文写作 AI 工作台：检索文献、核验引用并产出论文**

面向学术写作者的自托管 AI 工作台，覆盖五个流程：从主题生成综述或研究论文、按审稿意见逐条修订已有稿件（PDF 或 LaTeX zip）、对照目标期刊做基准对标与投稿要求逐项核验、对图表做多模态审查（6 项确定性检查 + 可选视觉模型检查）、从真实数据集编译 pgfplots/TikZ 矢量图。核心机制是证据分级（Retrieved ≠ Verified ≠ Grounded）、17+ 条确定性质量门与 15 个人工决策点。需配置模型 API key 才能运行 agent 调用；LaTeX 工具链与 Python+PyMuPDF 为可选依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐条处理审稿意见的修订流水线，每处补丁经机器验证事实与引用保留
- 证据分级门控：逐字引用、权威元数据与语义检查通过后才可被引用
- 15 个人工决策点暂停运行并持久化，重启后可恢复
- 多源文献检索（OpenAlex/Semantic Scholar/arXiv/AMiner）+ BM25 混合检索，无需向量数据库

## 适用场景

- 从研究主题或想法出发生成带真实引用的综述或研究论文初稿
- 导入已投稿件和审稿意见，逐条生成可审计的修订
- 投稿前对照目标期刊的官方要求逐项检查稿件
- 从 CSV/XLSX/JSON 数据集生成出版级矢量图表

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L6: **PaperTeam is a self-hosted AI workbench for academic writing.** It searches real
> L143: |Evidence grounding|**Retrieved ≠ Verified ≠ Grounded**: candidate evidence passes verbatim-quote, authoritative-m
> L146: |Human-in-the-loop|15 decision points (outline, plan, feasibility, revision overflow, thesis scope/version/contrib

## 星数曲线

```mermaid
xychart-beta
    title "JiahongXu88/PaperTeam 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 77 --> 96
    line [95, 85, 78, 78]
```

2026-11-22 95 → 2026-12-21 78（-17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `12f881eabbd5` · [字段定义](../../DATASET.md)*
