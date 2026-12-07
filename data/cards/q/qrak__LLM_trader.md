# qrak/LLM_trader

⭐ 143 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/qrak/LLM_trader) · [官网](https://semanticsignal.qrak.org) · 个人维护

**用 LLM 读市场做模拟交易的 Python 交易 agent，全程留痕**

Semantic Signal 是一个实验性交易 agent：每根 K 线收盘后将市场指标、新闻与已平仓交易记忆发给文本模型，再用确定性风险规则校验模型答案；图表仅用于仪表盘与 Discord 展示，不作为模型输入。默认为 paper trading（模拟盘），公开结果为模拟数据，实盘下单需另配独立 executor。提供 Web 仪表盘、公开交易账本与结果复现脚本；仅支持 Python 3.13，约需 3 GB 磁盘和一个 API key（或本地兼容服务器）。README 明示属实验软件，非投资建议。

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

- 每周期将指标+新闻+平仓交易记忆作为文本输入给 LLM，输出经确定性风险规则校验
- 公开 67 天模拟盘账本（23 笔交易）并提供脚本一键复现全部数字
- Web 仪表盘展示收益、当前决策与推理成本
- README 明确声明结果不构成盈利证据、不计交易费

## 适用场景

- 在模拟盘上实验 LLM 驱动的交易策略
- 用公开账本与复现脚本核查 agent 每笔决策与亏损
- 通过仪表盘和 Discord 跟踪 agent 的实时决策

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L13: **Semantic Signal** is an experimental trading agent. On each closed candle it sends market indicators, news and cl
> L53: python start.py               # dashboard at http://localhost:8000

## 星数曲线

```mermaid
xychart-beta
    title "qrak/LLM_trader 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-12-03", "2026-12-07"]
    y-axis "stars" 134 --> 144
    line [135, 140, 141, 143, 143]
```

2026-11-07 135 → 2026-12-07 143（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b03bd84948d6` · [字段定义](../../DATASET.md)*
