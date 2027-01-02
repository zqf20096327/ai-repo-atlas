# FeijiangHan/PaperForge

⭐ 950 · 推送 2026-12-20 · [GitHub](https://github.com/FeijiangHan/PaperForge) · 个人维护 · 中文 README

**面向 LLM 用户的论文深度阅读 Prompt 与 Agent 技能集**

一套论文阅读 Prompt 与 Claude/Codex Skill 文件，提供中英文 SKILL.md 与可复制的 System Prompt（精简版/完整版）。设计目标是从论文中重建作者思考路径、拆解论证结构、识别关键假设并发现新研究问题。给出四种使用方式：放入 Skill 目录、粘贴为 System/Custom Instructions、让 LLM 对比合并已有 prompt（自我进化）、以及由 GPT 生成文科社科方向定制版。当前版本侧重理工科重实验与方法论的论文。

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

- 提供中文/英文两份 SKILL.md 可安装为 Claude/Codex Skill
- 一键复制版 System Prompt（精简/完整两种）支持粘贴到 ChatGPT Project 或对话
- Option C：让 LLM review 本仓库并与已有 prompt 合并进化
- Option D：提供面向文科社科方向的定制生成模板

## 适用场景

- 日常用 ChatGPT 读论文，想要超越单纯总结的深度分析
- 将技能装进 Claude/Codex，随对话随时调用论文阅读流程
- 已有自己的阅读 prompt，想和这套流程合并迭代
- 把流程改造为社科、历史、法学等方向的论文阅读版本

## 场景标签

`提示工程` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The best research paper reading prompt & agent skill for ChatGPT, Claude, and any LLM. Distilled from 3 years of A
> L13: 安装 .agents/skills/paper-reading-zh/SKILL.md（中文）或 .agents/skills/paper-reading/SKILL.md（English），并放在对应的 Skill 目录中。

## 星数曲线

```mermaid
xychart-beta
    title "FeijiangHan/PaperForge 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 931 --> 951
    line [932, 934, 940, 943, 945, 949, 950, 950]
```

2026-12-21 932 → 2027-01-02 950（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `199fea38a777` · [字段定义](../../DATASET.md)*
