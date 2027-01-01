# Stepuuu/portfolio-daily-tracker

⭐ 49 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Stepuuu/portfolio-daily-tracker) · 个人维护 · 中文 README

**自托管个人投资组合记录与复盘工具，支持 agent 辅助研究**

自托管的交易记录与复盘工具，覆盖 A 股、港股和美股，支持多账户、三币种（CNY/HKD/USD）并以人民币汇总。核心机制：将自身交易结果与不交易（持有不动）对比；每个价格标注来源与时间，无法核实的标记为 Estimated；所有记账需人工确认且可撤销。支持 CSV/XLS 导入（预设同花顺/东方财富/通达信格式）、每日简报、回测与可复现研究实验。助手功能可选接入，仅能提出建议，不连接券商、不下单、不提供投资建议。无登录机制，需保持在本机使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交易复盘：买卖贡献与持有不动策略对比
- 价格来源与时效标注，未核实价格标记 Estimated
- 支持移动均线/反弹/突破三类规则回测，含 A 股交易规则与参数搜索
- API/CLI/MCP 扩展与 agent 驱动的研究实验（Research lab）

## 适用场景

- 记录并复盘自己在 A 股、港股、美股的每笔交易
- 回测简单交易规则并与持有不动策略对比
- 每天开盘前后查看持仓预警与计划执行检查
- 用 agent 在自托管环境中做可复现的量化研究实验

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L159: ## The assistant proposes, you decide
> L161: Everything above works without it. If you want one, connect DeepSeek, OpenAI, Anthropic or any OpenAI-compatible e
> L164: - **It can only propose.** Entries, alerts, plans and the conclusions it would like to remember are previews that 

## 星数曲线

```mermaid
xychart-beta
    title "Stepuuu/portfolio-daily-tracker 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 47 --> 50
    line [48, 49, 49]
```

2026-12-02 48 → 2027-01-01 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `79b9661cc84c` · [字段定义](../../DATASET.md)*
