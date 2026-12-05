# JiahongXu88/PaperTeam

⭐ 95 · TypeScript · MIT · 推送 2026-11-16 · [GitHub](https://github.com/JiahongXu88/PaperTeam) · 个人维护 · 中文 README

**面向学术写作者的文献核验与论文写作 Agent 工作台**

自托管的学术写作 AI 工作台（Node 后端 + Web 前端）：从选题出发检索 OpenAlex/Semantic Scholar/arXiv/AMiner 文献，经逐字引用与元数据校验的证据落地流程后起草、评审、修订并编译 LaTeX/PDF；支持按审稿意见逐条修订已有稿件并输出分类结论，提供期刊投稿要求核对、基准对比、图表确定性检查与从真实数据生成矢量图。流程含 15 个人工决策点，模型按角色分配，未配置模型时应用仍可运行。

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

- 证据落地管线：候选证据须通过逐字引用、权威元数据与语义检查才可被引用
- 按审稿意见逐条修订稿件，补丁经范围/事实/引用保留的机器校验
- 17+ 条确定性质量门规则与独立的构建门（真实 LaTeX 编译）
- 从 CSV/XLSX/JSON 数据经 pgfplots/TikZ 确定性生成矢量图

## 适用场景

- 输入选题自动完成综述的检索、写作与 PDF 编译
- 上传已有论文与审稿意见，逐条生成可核验的修订
- 投稿前核对目标期刊官方要求与稿件合规性
- 将实验数据集编译为出版级矢量图并核验图注数字

## 场景标签

`科研工具` `RAG` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L6: **PaperTeam is a self-hosted AI workbench for academic writing.** It searches real
> L32: - **Survey / review paper** — enter just a topic. PaperTeam plans the research,

## 星数曲线

```mermaid
xychart-beta
    title "JiahongXu88/PaperTeam 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-05"]
    y-axis "stars" 92 --> 96
    line [95, 93, 95, 95]
```

2026-11-02 95 → 2026-12-05 95（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `b87ec3442f94` · [字段定义](../../DATASET.md)*
