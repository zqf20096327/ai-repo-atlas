# CameronScarpati/lob-regime-scanner

⭐ 20 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/CameronScarpati/lob-regime-scanner) · 个人维护

**用高斯 HMM 从加密货币订单簿推断市场状态的开源学习项目**

端到端流水线：从 Tardis.dev 下载 Level 2 快照，计算 36 个微观结构候选特征（OFI、VPIN、Kyle's λ 等）并筛选 8 个输入三状态 Gaussian HMM，用 Baum-Welch 拟合、前向算法因果解码，输出 Quiet/Trending/Toxic 三类状态，并以 Plotly Dash 四面板仪表盘展示。作者定位为个人学习项目，结论基于合成数据，未在真实市场数据上验证；回测按下一根 bar 成交并计入费用与滑点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 36 候选特征工程（OFI 两种表述、VPIN、Kyle's λ、波动率等），HMM 使用其中精选 8 个
- 三状态 Gaussian HMM，Baum-Welch EM 拟合、前向算法因果解码，状态按方差排序命名
- 可选 C++17/pybind11 订单簿重建引擎与 make bench 基准测试
- 交互式 Plotly Dash 四面板仪表盘与 4 个 Jupyter notebook

## 适用场景

- 学习隐藏马尔可夫模型与订单簿微观结构分析的完整流程
- 在 Tardis 免费样本数据上复现状态检测与回测图表
- 作为因果特征处理与前向解码的参考实现阅读

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: *A learning project exploring latent regimes in Level 2 order book data using*
> L26: Tardis L2 Snapshots ──▸ 36 Candidate Features (8 fitted) ──▸ Gaussian HMM ──▸ Regime Detection ──▸ Dashboard
> L154: The pipeline computes **36 candidate microstructure features** from Level 2 snapshots, feeds a curated subset to a

## 星数曲线

```mermaid
xychart-beta
    title "CameronScarpati/lob-regime-scanner 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-31"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-01 19 → 2026-12-31 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `93c060bb8b81` · [字段定义](../../DATASET.md)*
