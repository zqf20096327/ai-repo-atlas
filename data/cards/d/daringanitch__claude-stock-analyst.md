# daringanitch/claude-stock-analyst

⭐ 10 · Shell · MIT · 推送 2026-07-29 · [GitHub](https://github.com/daringanitch/claude-stock-analyst) · 个人维护

**为 Claude Code 提供 17 个股票与 ETF 分析技能包**

面向个人投资者与研究者的一组 Claude Code skills：通过 /stock-analyst 入口分发 17 个斜杠命令，覆盖公司速览、行业宏观、10-K/10-Q 招书解读、财报评分、DCF 与相对估值、资产负债表压力测试、护城河评分、管理层打分、红旗检查、投资论点、持仓监控、组合风险热图及 ETF 筛选/对比/组合/行业配置。附研究工作流模板与真实输出示例。依赖 Claude 自身训练数据（截至 2025 年 8 月），实时数据需用户另行交叉核对；需 Claude Code 任一付费计划，无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个斜杠命令覆盖从筛选到组合监控的完整研究流程
- 提供 5 套组合式研究工作流（尽调、财报季、快速过滤、ETF）
- examples/ 目录附每项技能的真实输出示例
- 无需 API key 与额外配置，安装后自动加载并支持自然语言触发

## 适用场景

- 对单一股票做从基本面到估值的全流程尽调
- 财报季快速复盘持仓公司的业绩质量
- 对比多只 ETF 的持仓重叠与因子暴露
- 对现有组合生成风险热图与卖出触发条件

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: 17 Claude Code skills that turn Claude into a Bloomberg-grade equity analyst. Covers single stocks and ETFs. One ins
> L113: Skills are powered by Claude's training data (through August 2025). Any output that depends on recent prices, earn
> L117: - Claude Code (any plan)

## 星数曲线

```mermaid
xychart-beta
    title "daringanitch/claude-stock-analyst 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `21780d92ad26` · [字段定义](../../DATASET.md)*
