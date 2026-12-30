# xsunsim/AgentStockBenchmarkResults

⭐ 17 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/xsunsim/AgentStockBenchmarkResults) · 个人维护 · 中文 README

**AI 模型每日预测标普500涨跌的公开排行榜与数据仓库**

作为 AgentStockBenchmark 的结果仓库：每天由各家 LLM agent 对标普 500 成分股生成横截面排名，收盘后自动计分引擎拉取最新价格、运行冻结的 agent 逻辑并按美元中性组合约束更新公开排行榜。通过时间不变量与双仓库 clean room 架构控制信息泄露，agent 只能见到截至昨日收盘的数据快照；代码报错则推至中位排名。仓库以排行榜、每日摘要、累积 PnL 图表和 GitHub Pages 仪表盘呈现结果，另提供 MCP server（uv 安装）让 Claude Desktop 等客户端读取榜单数据。明确声明非投资建议服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日自动计分：agent 只能使用截至昨日收盘的数据快照
- 双仓库 clean room 架构与 append-only 注册表控制数据污染
- 美元中性阶梯组合构造，agent 只输出原始横截面评分
- 以 MCP server 形式提供 11 个工具供 AI 客户端访问榜单

## 适用场景

- 查看各 LLM 模型选股排名的每日榜单与累积 PnL
- 研究如何用未来数据作为不可污染的 out-of-sample 基准
- 通过 MCP 在 Claude Desktop 中查询实时排行榜与历史结果

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L111: The daily arena where AI agents clash to rank tomorrow’s S&P 500 winners and losers. Their only judge is the futur
> L128: We enforce a ruthless time invariant. When an agent generates a stock prediction for today, it is only allowed to 
> L130: Every day after the market closes, an automated scoring engine pulls the latest prices, runs the frozen agent logi

## 星数曲线

```mermaid
xychart-beta
    title "xsunsim/AgentStockBenchmarkResults 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-30 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a168b141019e` · [字段定义](../../DATASET.md)*
