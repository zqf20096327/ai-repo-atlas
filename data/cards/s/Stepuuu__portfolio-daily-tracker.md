# Stepuuu/portfolio-daily-tracker

⭐ 49 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Stepuuu/portfolio-daily-tracker) · 个人维护 · 中文 README

**自托管股票交易日志与研究工具，覆盖A股/港股/美股多币种**

自托管的个人交易记录与回顾工具：手动录入或从券商文件导入交易，按公开行情计算各账户人民币市值，回答三类问题——交易相对不操作的增益、年度收益与指数对比、单只股票的买卖记录。包含回测（均线/反弹/突破规则与参数搜索）、每日盘前盘后简报、提醒与计划。助手功能可选，接入模型后仅能提出建议，所有条目需用户确认；不连接券商、不给投资建议、无多用户登录。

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

- 交易相对'不操作'的对比复盘，逐股展示贡献
- 回测模块含参数搜索与样本外检验说明，声明描述过去而非预测
- 支持同花顺/东方财富/通达信文件导入预设，CNY/HKD/USD 三币种
- 可选接入 DeepSeek/OpenAI/Anthropic 等 OpenAI 兼容端点的助手，仅提出待确认建议

## 适用场景

- 记录并复盘自己在A股/港股/美股的每笔交易
- 将持仓收益与沪深300/恒指/标普500指数对比
- 测试简单交易规则在历史数据上的表现
- 让 agent 收集行业与政策信息并交叉检验结论

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: A self-hosted record and review of your own trades in mainland Chinese (A-share), Hong Kong and US stocks.
> L164: You can keep the ledger, read statements, gather evidence and run backtests without a model. If you want one, conn

## 星数曲线

```mermaid
xychart-beta
    title "Stepuuu/portfolio-daily-tracker 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 47 --> 50
    line [48, 49, 49]
```

2026-12-03 48 → 2027-01-02 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4b3a1414fce3` · [字段定义](../../DATASET.md)*
