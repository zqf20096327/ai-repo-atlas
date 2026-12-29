# salylgw/gammath_spot

⭐ 14 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/salylgw/gammath_spot) · [官网](https://www.gammathworks.com/stockanalysissoftware) · 个人维护

**面向个人投资者的股票技术分析工具包，提供 gScore 评分与回测**

Gammath SPOT 是一个包含 GUI 与 CLI 的自助式股票技术分析工具集：数据抓取工具从公开行情源收集本地数据，评分工具计算 -1 到 +1 的 gScore（+1 表示被认为折价、-1 表示被认为溢价），另提供约五年期价格投影、基于微 gScore 的选股筛选、gScore 历史生成、历史数据回测与交易模拟。以 Python 包发布，也提供预构建 Docker 镜像与源码运行方式；GUI 不支持在 Docker 容器内运行；强化学习交易模拟器为可选组件且处于开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计算 -1 至 +1 的 gScore 及基于基本面与期权分析的微 gScore
- 提供约五年期价格投影与基于历史数据的策略回测
- 一体化 GUI 与七个 CLI 命令，输出 CSV/TXT/PDF 结果文件
- 可选的强化学习交易模拟器（tensorflow/gymnasium，开发中）

## 适用场景

- 为自选股票清单批量计算 gScore 排序辅助买卖决策
- 用回测统计检验自定义交易策略的历史表现
- 按基本面与期权微 gScore 筛选股票生成新观察清单
- 通过 Docker 容器在无本地环境的情况下试用 CLI 工具

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **S**tock **P**rice-**O**pining **T**oolset (SPOT) is a do-it-yourself stock technical analysis toolkit with both a 
> L7: SPOT also provides tools for price projection, gScore history generation, backtesting, stock screening and trade sim
> L24: |**Trading Simulator**|A reinforcement learning (RL) trading agent that trains on gScore history and recommends act

## 星数曲线

```mermaid
xychart-beta
    title "salylgw/gammath_spot 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d1f754733e04` · [字段定义](../../DATASET.md)*
