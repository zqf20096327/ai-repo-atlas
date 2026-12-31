# georgedouzas/sports-betting

⭐ 888 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/georgedouzas/sports-betting) · [官网](https://georgedouzas.github.io/sports-betting) · 个人维护

**体育博彩建模 Python 工具箱：下载数据并预测价值投注**

sports-betting 是用于构建、测试和运行体育博彩模型的 Python 工具箱，可从 Python 或 AI agent 调用。两大功能：dataloader 对象从统计数据源和可选赔率源抓取并整理数据；bettor 对象（scikit-learn 估计器）在训练数据上定义投注策略并预测即将进行比赛的价值投注。库止步于价值投注，下注由用户自行完成。提供 MCP server（mcp extra）供 agent 调用全部 Python API，开发用 PDM 管理。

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

- dataloader 从统计源与赔率源抓取并整理建模数据
- bettor 将 scikit-learn 分类器转为投注策略并回测预测价值投注
- 提供 MCP server 使 AI agent 可执行数据探索、建模、回测到下注的完整任务
- ClassifierBettor 支持以逻辑回归等分类器构建 bettor 并输出 ROI/收益率回测表

## 适用场景

- 获取足球联赛的历史数据与赔率并构建预测模型
- 回测投注策略并查看 ROI 与收益率指标
- 通过 AI agent 完成从数据探索到预测价值投注的完整流程

## 场景标签

 · 领域:体育分析/博彩建模

## 证据(README 行号)

> L17: `sports-betting` is a toolbox for building, testing, and running sports betting models. You can use it from Python 
> L29: A bettor object defines a betting strategy on the training data and predicts the value bets in the upcoming matches
> L44: An AI agent uses the library through the MCP server. Install it with the `mcp` extra.

## 星数曲线

```mermaid
xychart-beta
    title "georgedouzas/sports-betting 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 851 --> 891
    line [854, 856, 857, 858, 860, 861, 862, 863, 866, 867, 868, 873, 874, 875, 876, 877, 878, 879, 881, 888]
```

2026-12-01 854 → 2026-12-31 888（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `06d4a60a0d51` · [字段定义](../../DATASET.md)*
