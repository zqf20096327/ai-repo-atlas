# checkpaper/audits

⭐ 3 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/checkpaper/audits) · [官网](https://checkpaper.app) · 组织维护

**对高影响力论文做可复现数字一致性核查并公开审计清单**

CheckPaper Audits 收录对当前受关注论文（Hugging Face Daily Papers、广受报道的研究）的一致性审计：每条审计列出论文正文数字与其自身表格、图表或引用来源不符之处，并附带从原始 PDF 重新计算该发现的脚本。发现由 CheckPaper（一个 AI 论文审查工具）产生，每条经人工核实后发布；流程为先私下告知作者，作者回复与更正会附在审计中。截至 2026-12-03 共 164 条审计，73 条获作者回应，37 条导致已做或承诺的更正。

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

- 每条审计附可从原始 PDF 重算发现的脚本
- 发现先私下告知作者，回复与更正公开附加
- 截至 2026-12-03：164 条审计、73 条作者回应、37 条更正

## 适用场景

- 发表论文前自查数字与表格、图表是否一致
- 读者查看某篇受关注论文的数字是否经过核查
- 作者对审计结论有异议时在 issue 中提出更正

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Reproducible consistency checks of influential research papers. Each audit lists numbers in a paper that disagree wi
> L5: We check papers people are reading right now: Hugging Face Daily Papers, widely covered studies and papers under pub
> L17: As of 2026-12-03: 164 audits; the authors responded to 73, and 37 led to a correction that has been made or promise

## 星数曲线

```mermaid
xychart-beta
    title "checkpaper/audits 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `ffbf3f2c1458` · [字段定义](../../DATASET.md)*
