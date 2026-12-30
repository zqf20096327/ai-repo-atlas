# rollingSirius/equity-research-skill

⭐ 508 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/rollingSirius/equity-research-skill) · [官网](https://x.com/rollingSirius) · 个人维护 · 中文 README

**给 AI 工具的股票深度研报技能：九章单股与财报深挖**

一个面向支持 skills/agent 指令的 AI 工具的股票研究技能，输出九章结构的单股深度报告与财报深度分析，围绕预期差组织内容，估值环节由 scripts/dcf.py 脚本执行 DCF、反向 DCF、EPV、EVA、SOTP 等方法，关键假设以 JSON 存档并可做 Monte Carlo；含 A–D 盈利可信度评级与 20 个行业附录，覆盖美股、港股与 A 股。安装方式为将仓库链接发给 AI 工具，无 SoSoValue 账户或 API key 亦可运行。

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

- 九章深度报告与九章财报深挖两种模式
- DCF/反向 DCF/EPV/EVA/SOTP 等估值由 dcf.py 脚本执行，假设以 JSON 存档
- 盈利质量审查输出 A–D 评级，C/D 级否决买入动作
- 20 个行业附录按价值链路由加载，覆盖美/港/A 股市场

## 适用场景

- 系统研究一家公司并产出可追溯的深度研报
- 财报发布后评估业绩改变了什么并更新模型
- 用多方法交叉验证估值并做敏感性检验

## 场景标签

`金融量化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Possibly the deepest AI equity-research skill.**
> L13: The goal of this skill is not to generate a few paragraphs of stock summary, but to make AI tools follow something 
> L145: Copy this repo link and send it to any AI tool that supports skills or agent instructions:

## 星数曲线

```mermaid
xychart-beta
    title "rollingSirius/equity-research-skill 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 486 --> 510
    line [488, 489, 492, 494, 495, 497, 499, 500, 501, 502, 503, 504, 505, 506, 508]
```

2026-12-01 488 → 2026-12-30 508（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d60b7596fb7a` · [字段定义](../../DATASET.md)*
