# JiahongXu88/PaperTeam

⭐ 79 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/JiahongXu88/PaperTeam) · 个人维护 · 中文 README

**自托管科研写作 AI 工作台：文献检索、证据核验到论文成稿**

自托管的学术写作 AI 工作台，覆盖四类流程：从主题/想法生成综述或研究论文、按审稿意见逐条修订已有稿件（PDF/LaTeX 导入）、对照目标期刊做基准评估与投稿要求核验、从真实数据集确定性编译矢量图表。核心机制包括证据三级校验（检索≠核验≠落地，逐字引文锚定）、17+ 确定性质量门、15 个人工决策点与范围受限补丁修订。Node.js 实现，含 Web 工作台与 CLI；需自行配置模型 API key，未配置时 agent 调用返回结构化错误。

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

- 逐字引文锚定与 Crossref/OpenAlex/arXiv 引用核验的证据落地机制
- 17+ 确定性质量门与 15 个人机决策点（检查点持久化）
- 按角色分配模型（Writer/Researcher/Reviewers/Planner），3 种协议内置与自定义 provider
- 确定性图表编译：PlotSpec → pgfplots/TikZ → 矢量 PDF，非生成式图像模型

## 适用场景

- 从研究主题生成有真实文献支撑的综述并编译 PDF
- 按审稿意见逐条修订稿件并保留事实与引用
- 论文投稿前对照目标期刊官方要求逐项核查
- 从实验数据生成出版级矢量图表

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L6: **PaperTeam is a self-hosted AI workbench for academic writing.** It searches real
> L41:  through outline → section writing → citation verification → review → revision →
> L147: |Model configuration|Per-role model assignment (Writer / Researcher / Reviewers / Planner), built-in and custom pr

## 星数曲线

```mermaid
xychart-beta
    title "JiahongXu88/PaperTeam 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-20", "2026-12-26", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 77 --> 96
    line [95, 85, 78, 79, 78, 79, 79]
```

2026-12-04 95 → 2027-01-02 79（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `b391cc09ca40` · [字段定义](../../DATASET.md)*
