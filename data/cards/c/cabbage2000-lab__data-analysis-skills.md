# cabbage2000-lab/data-analysis-skills

⭐ 29 · HTML · MIT · 推送 2026-12-01 · [GitHub](https://github.com/cabbage2000-lab/data-analysis-skills) · 个人维护 · 中文 README

**面向业务用户的 agent 数据分析技能，生成 HTML 报告**

一个可安装到 Claude Code、Codex CLI、WorkBuddy 等 agent 的数据分析 Skill：输入 CSV/Excel/JSON/TSV 文件后，先确认业务语境，再经数据理解、清洗、指标计算、分析五个阶段，交付单文件交互式 HTML 报告（固定六节结构、结论前置、每图配解读、附录记录数据处理决策）。覆盖零售、SaaS、自媒体、财务、基金、地产、建筑、教培等行业视角，支持 A/B 检验、时间序列、因果推断等方法模块按需加载；声明不虚构行业基准、不做网页抓取、不连数据库。提供四种安装途径，支持中英文报告输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件交互式 HTML 报告：结论前置、每图配解读、数据处理决策可追溯
- 支持 Claude Code / Codex CLI / WorkBuddy 三个宿主及任何读取 SKILL.md 的工具
- 多数据集输入时枚举全部来源并与用户确认关联策略
- 声明不虚构行业基准、不强行从小样本下结论

## 适用场景

- 把季度订单数据交给 agent，获得行业视角的叙事分析报告
- 快速检验 A/B 测试中某变体是否显著更优
- 为预算执行表生成 FP&A 视角的业务回顾

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: This is an **Agent Skill** for data analysis — one package installs into Claude Code, the Codex CLI, WorkBuddy and o
> L11: **See it first**: open `examples/sample_report.html` in your browser — a real generated SaaS business review (36 mo

## 星数曲线

```mermaid
xychart-beta
    title "cabbage2000-lab/data-analysis-skills 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-22"]
    y-axis "stars" 24 --> 30
    line [25, 26, 28, 29, 29]
```

2026-11-23 25 → 2026-12-22 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9020e9e26d11` · [字段定义](../../DATASET.md)*
