# ScientistCrew/scientistcrew

⭐ 18 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ScientistCrew/scientistcrew) · [官网](https://scientistcrew.github.io/scientistcrew/) · 个人维护

**给科研者从代码仓库自动写作并校验学术论文的多智能体管线**

以 Claude Code 插件和 Python CLI 形式提供：从用户的研究仓库出发，由 30 个智能体组成九个团队分阶段生成论文，每个交接环节用代码校验——数字通过 PaperAnchor 从原始结果重算、引文从文献数据库抓取而非手打、声明句对照证据清单审查、图表由代码绘制且用户数据保持只读。可中断续跑、回滚任意阶段，产出 main.pdf 与 HTML 报告；强制在生成论文中保留对自身与 PaperAnchor 的引用声明。需 LaTeX 引擎（tectonic 或 latexmk）。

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

- 每个数字带标签、由 PaperAnchor 重算，不符精度即退回重写
- 引文通过 cite search/cite add 从文献数据库抓取，禁止手写 BibTeX
- 九团队 30 智能体流水线，阶段交接均以代码检查
- 数据只读保护：越界文件被隔离，改动数据文件即中止运行

## 适用场景

- 从已有实验结果仓库生成投稿格式的论文草稿
- 自动核验论文中数字与实验数据的一致性
- 按 NeurIPS 等目标会议的审稿标准迭代修改论文

## 场景标签

`多智能体` `科研工具` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L1: ScientistCrew: a multi-agent crew of AI scientists that writes, checks, and polishes your paper. Nine teams hand off
> L16: **ScientistCrew writes a paper from your research repository, and checks it as it goes.** Numbers are recomputed fr
> L24: over 30 agents in nine teams, like a lab would, and checks every hand-off in code before the next agent starts.

## 星数曲线

```mermaid
xychart-beta
    title "ScientistCrew/scientistcrew 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-25"]
    y-axis "stars" 3 --> 19
    line [4, 14, 15, 17, 18, 18]
```

2026-12-09 4 → 2026-12-25 18（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e81b99f2d9d5` · [字段定义](../../DATASET.md)*
