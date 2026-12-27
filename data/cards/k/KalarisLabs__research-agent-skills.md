# KalarisLabs/research-agent-skills

⭐ 340 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/KalarisLabs/research-agent-skills) · [官网](https://skills.kalarislabs.com) · 组织维护

**给科研 AI agent 用的 250 个学术研究技能库**

Kalaris Labs 维护的开源技能库（MIT 许可），提供 250 个遵循开放 Agent Skills 格式的文件夹式技能，覆盖文献综述、引文核验、基金申请、伦理审批、统计检查、论文写作与投稿等科研全流程。技能含步骤说明、参考笔记与小脚本，agent 仅在任务需要时加载。支持通过 npm、Python、GitHub CLI、shell 脚本等方式安装到 Claude Code、Codex、Cursor 等多种 agent 环境。官方声明不代做实验、不代提交，作者仍需对每个结论负责；2.0 新增的 47 个技能尚无任务结果评测。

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

- 250 个技能覆盖资助、伦理、文献、分析、写作、投稿、可复现性等阶段
- citation-verification 技能核对 Crossref、DataCite、OpenAlex 与 arXiv 中的引文并标记缺失/重 retract
- 脚本重算 p 值、检查统计假设，未证实事实标记为 [UNVERIFIED: reason]
- 支持 npm/Python/gh/shell/手动复制等多种安装途径

## 适用场景

- 投稿前核验参考文献是否存在、DOI 是否匹配、是否被撤稿
- 让 agent 按 PRISMA 2020 流程做系统性文献综述
- 起草伦理申请、数据管理计划与知情同意书
- 给手稿做统计一致性与 AI 腔润色检查

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L33:  Works with any agent that reads the open Agent Skills format.
> L35: Research Agent Skills is a free, open-source library of ** 250 agent skills** for academic and scientific

## 星数曲线

```mermaid
xychart-beta
    title "KalarisLabs/research-agent-skills 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 186 --> 350
    line [199, 202, 205, 213, 225, 228, 231, 236, 244, 255, 259, 262, 268, 274, 278, 281, 283, 293, 295, 297, 301, 315, 325, 329, 334, 335, 337]
```

2026-11-28 199 → 2026-12-27 337（+138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d34971914685` · [字段定义](../../DATASET.md)*
