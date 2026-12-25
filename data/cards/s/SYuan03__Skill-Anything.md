# SYuan03/Skill-Anything

⭐ 359 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/SYuan03/Skill-Anything) · [官网](https://SYuan03.github.io/Skill-Anything/) · 个人维护 · 中文 README

**把 PDF/视频/网页等任意资料转成测验、闪卡与间隔重复学习包的 CLI**

以 Python CLI（sa 命令）提供的知识提取与学习材料生成工具：输入 PDF、视频、音频讲座、网页、Markdown、GitHub 仓库等来源，生成 12 节学习指南、结构化 YAML、单文件离线 HTML 学习站点、Anki TSV 与 SKILL.md 包。每条生成的题目/闪卡须带经原文逐字核验的引用，sa audit --strict 提供确定性审计门；长文档走分节 map-reduce 与磁盘缓存。默认学习包输出，Agent Skill 导出为可选项。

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

- 任意来源一键生成含测验、闪卡、练习的 12 节学习包
- 逐字引用核验与 sa audit --strict 确定性审计
- 单文件零依赖离线 HTML 学习站点与 Anki TSV 导出
- 跨语言输出（--lang）与 CJK 分句/分块支持

## 适用场景

- 把论文 PDF 转成带测验和闪卡的复习材料
- 为团队新人从仓库生成上手学习包
- 把讲座录音整理成可离线访问的互动学习站
- 生成可导入 Anki 的间隔重复卡片

## 场景标签

`教程课程` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L14:  Turn any PDF, video, webpage, audio lecture, Markdown note, GitHub repo, or <code>SKILL.md</code> into a citation-
> L38: - **Verifiable citations & strict audit (`sa audit --strict`)** — Every LLM-generated quiz question, flashcard, and
> L143: 1. **Study Pack (default)**: a structured learning package built from raw source material

## 星数曲线

```mermaid
xychart-beta
    title "SYuan03/Skill-Anything 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 353 --> 363
    line [354, 356, 357, 358, 360, 361, 362, 361, 358, 355, 356, 355, 358, 359, 359]
```

2026-11-26 354 → 2026-12-25 359（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `507649850910` · [字段定义](../../DATASET.md)*
