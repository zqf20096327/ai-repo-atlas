# KalarisLabs/research-agent-skills

⭐ 340 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/KalarisLabs/research-agent-skills) · [官网](https://skills.kalarislabs.com) · 组织维护

**面向科研人员的 AI agent 学术技能库：250 个技能覆盖文献、引用与写作**

由 Kalaris Labs 维护的开源技能库，以 Agent Skills 开放格式提供 250 个学术研究技能，每个技能是含分步指令、参考笔记与脚本的文件夹，agent 按任务需要加载。覆盖引用核验（对照 Crossref/DataCite/OpenAlex/arXiv 标记不存在、错配与撤稿文献）、PRISMA 系统综述、实验设计、统计复算、去 AI 腔改写、伦理申请与可复现打包等 21 类场景。事实核验采用脚本查证、失败即标注 [UNVERIFIED] 的规则。需 Node.js 18+，脚本类技能需 Python 3.9+；不代做实验、不代提交，作者仍对结论负责。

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

- 250 个技能按 21 类组织，覆盖科研全流程（基金、伦理、文献、分析、写作、投稿）
- citation-verification 技能对照 Crossref、DataCite、OpenAlex、arXiv 核验每条引用
- 未确认事实标注 [UNVERIFIED: reason]，统计检查以脚本复算而非模型猜测
- 兼容任何读取开放 Agent Skills 格式的 agent

## 适用场景

- 投稿前让 agent 逐条核验参考文献是否存在、是否被撤稿
- 让 agent 按 PRISMA 2020 跑系统性文献综述
- 起草结果章节后自动去除 AI 腔调的措辞
- 打包代码与数据生成可复现的 replication package

## 场景标签

`科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L37: Research Agent Skills is a free, open-source library of ** 250 agent skills** for academic and scientific
> L35:  Works with any agent that reads the open Agent Skills format.
> L161: research writing · journal formats · literature review · ideation and design · data science and ml · visualization

## 星数曲线

```mermaid
xychart-beta
    title "KalarisLabs/research-agent-skills 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 189 --> 353
    line [202, 205, 213, 225, 228, 231, 236, 244, 255, 259, 262, 268, 274, 278, 281, 283, 293, 295, 297, 301, 315, 325, 329, 334, 335, 337, 340]
```

2026-11-29 202 → 2026-12-28 340（+138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e11da812eeab` · [字段定义](../../DATASET.md)*
