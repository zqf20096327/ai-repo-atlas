# Companion-Inc/feynman

⭐ 11,134 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Companion-Inc/feynman) · [官网](https://feynman.is) · 组织维护

**面向科研人员的开源 AI 研究代理 CLI**

以命令行形式运行的 AI 研究代理，提供 deepresearch、文献综述、论文评审、论文审计、复现计划、训练配方、对比矩阵、论文草稿、实验循环、总结等 10 个工作流，结果写入 outputs/ 与 papers/ 目录并生成来源溯源文件。安装后需运行 feynman setup 登录模型 provider，支持本地模型与 Zed 等编辑器，可经 MCP 添加 Zotero 等自有工具；检索 alphaXiv、Semantic Scholar、arXiv、PubMed 等学术源并读取本地 PDF。默认向 PostHog 发送匿名遥测，可用环境变量关闭。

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

- 10 个研究工作流（文献综述、深度调研、论文评审/审计/复现、草稿撰写等）
- 生成 provenance 文件记录引用来源与已核验内容
- 检索 alphaXiv/Semantic Scholar/arXiv/PubMed 等 10+ 学术源并读取本地 PDF
- 基于 Pi 运行四个研究 agent（researcher/verifier/reviewer/writer），支持 MCP 扩展工具

## 适用场景

- 对某个研究主题做带引用核查的深度文献综述
- 评审自己的论文草稿并获取修改计划
- 对照论文的公开代码核验其声明
- 生成 ML 训练配方与复现方案

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  The open source AI research agent.
> L38: feynman "what do we know about scaling laws"
> L62: Feynman searches alphaXiv, Semantic Scholar, OpenAlex, arXiv, PubMed, Europe PMC, bioRxiv, medRxiv, Crossref, the w

## 星数曲线

```mermaid
xychart-beta
    title "Companion-Inc/feynman 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10062 --> 11231
    line [10159, 10162, 10166, 10175, 10183, 10194, 10200, 10206, 10221, 10227, 10231, 10236, 10241, 10242, 10251, 10254, 10258, 10260, 10265, 10271, 10272, 10365, 10683, 11069, 11134]
```

2026-12-02 10,159 → 2027-01-01 11,134（+975）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `950996332626` · [字段定义](../../DATASET.md)*
