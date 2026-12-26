# KalarisLabs/research-agent-skills

⭐ 335 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/KalarisLabs/research-agent-skills) · [官网](skills.kalarislabs.com) · 组织维护 · 中文 README

**为 AI agent 提供 250+ 学术科研技能的开源技能库**

由 Kalaris Labs 维护、遵循开放 Agent Skills 格式的技能库：每个技能是一个含步骤说明、参考笔记与可选脚本的文件夹，agent 在任务需要时按需读取。覆盖引文核验、PRISMA 系统综述、统计诊断、伦理申请、论文写作与投稿、可复现打包等科研环节；关键机制包括用脚本查证 DOI 与 p 值、将未确认事实标记为 [UNVERIFIED]。不代做实验或投稿，作者责任仍归用户。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 250+ 技能，按 21 类科研领域与环节组织
- citation-verification 对 Crossref/DataCite/OpenAlex/arXiv 逐条核验引文并标记撤稿
- 用脚本而非模型猜测重算统计量，未确认事实标注 [UNVERIFIED]
- 支持 npx skills、Claude Code 插件、Python、GitHub CLI、shell 脚本等多种安装方式

## 适用场景

- 投稿前核验参考文献是否存在、匹配与被撤稿
- 让 agent 按 PRISMA 2020 流程做系统综述
- 起草并润色论文段落、去除 AI 腔
- 打包代码与数据形成可复现的 replication package

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L35: Research Agent Skills is a free, open-source library of ** 250+ agent skills** for academic and scientific
> L36: research. Each skill is a folder with step-by-step instructions, reference notes and, where useful, small scripts. 
> L127: Skills with scripts need Python 3.9 or newer. The optional Python installer needs 3.11 or newer. Tool permissions 

## 星数曲线

```mermaid
xychart-beta
    title "KalarisLabs/research-agent-skills 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 180 --> 349
    line [194, 199, 202, 205, 213, 225, 228, 231, 236, 244, 255, 259, 262, 268, 274, 278, 281, 283, 293, 295, 297, 301, 315, 325, 329, 334, 335]
```

2026-11-27 194 → 2026-12-26 335（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `08d35bf5870a` · [字段定义](../../DATASET.md)*
