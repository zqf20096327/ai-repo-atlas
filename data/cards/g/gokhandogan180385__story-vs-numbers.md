# gokhandogan180385/story-vs-numbers

⭐ 18 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/gokhandogan180385/story-vs-numbers) · 个人维护

**面向 SEC 上市公司的财报风险开源预警筛查工具**

基于 SEC EDGAR 免费公开数据的财报风险预警系统：对任意 SEC 上市公司生成 Low/Elevated/High 风险卡片，每个标记附日期与英文说明。三层独立信号——会计比率（Beneish M-score、Benford 定律、应计项目）、财报新闻稿宣传语与基本面差距、EDGAR 机器可读警告事件。含 9 家重述公司回测（中位提前约 26 个月），提供 screen/分析脚本、Word 报告与交互式仪表盘。作者声明回测样本小、阈值待调优，输出非投资建议。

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

- 三层独立信号：会计比率、新闻稿叙事与基本面差距、EDGAR 警告事件
- 9/9 重述案例在重述通知前至少触发一个早期信号，中位提前约 26 个月
- 仅用公开 EDGAR 数据，无需 API key，每个标记附可复现的英文说明
- 无后见之明设计：每个财年仅取首次申报的原始数据

## 适用场景

- 法务会计对可疑公司排序优先核查年份
- 审计师在承接客户时做独立欺诈风险评估
- 投资者买入前检查自选清单的风险标记
- 合规团队监控交易对手的迟报与审计师变更

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L57: 1. **Numbers.** Forensic-accounting ratios on XBRL financial data *as first reported*: Beneish M-score, days sales 
> L58: 2. **Story.** Promotional language in earnings releases set against the same quarter's fundamentals, Loughran-McDon
> L59: 3. **EDGAR warnings.** Machine-readable filing events: late-filing notices (NT 10-K/10-Q), auditor changes (8-K Ite

## 星数曲线

```mermaid
xychart-beta
    title "gokhandogan180385/story-vs-numbers 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6 --> 20
    line [7, 19, 18, 18]
```

2026-12-06 7 → 2026-12-25 18（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `091114c2c163` · [字段定义](../../DATASET.md)*
