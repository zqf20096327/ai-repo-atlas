# aasimansari1/market-regime-detection

⭐ 72 · Python · 推送 2026-12-27 · [GitHub](https://github.com/aasimansari1/market-regime-detection) · [官网](https://aasimansari1.github.io/market-regime-detection/) · 个人维护

**用 NumPy 手写 HMM 检测 Nifty 50 市场波动状态的量化研究项目**

面向量化研究者：用纯 NumPy 从零实现高斯隐马尔可夫模型（Baum-Welch、scaled forward–backward，约 90 行），将 Nifty 50 每日标注为平静/过渡/压力三种波动状态。核心机制包括：仅用 filtered 状态避免未来信息、每 21 交易日 walk-forward 重拟合、按波动率排序重键状态标签；回测计入 5 bps 交易成本。数据经 yfinance 下载并缓存，含 VIX 可选特征。README 如实报告策略跑输买入持有。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 NumPy 从零实现高斯 HMM（EM 拟合与 filtered/smoothed 推断）
- walk-forward 扩展窗口重拟合协议，仅使用当日之前数据
- 按 realized volatility 排序重键状态标签，保持标签语义稳定
- 回测计入交易成本，并如实报告跑输基准的结果

## 适用场景

- 研究波动率状态检测在指数择时中的实际效果
- 学习避免前视偏差的 walk-forward 回测实现
- 复现或扩展市场状态标注的量化分析流程

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L10: A Gaussian Hidden Markov Model labels each day as one of *k* latent states.
> L59: and needs MSVC build tools. src/ghmm.py implements the Gaussian
> L60: HMM (Baum-Welch, scaled forward–backward) in ~90 lines of numpy, with

## 星数曲线

```mermaid
xychart-beta
    title "aasimansari1/market-regime-detection 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 71 --> 73
    line [72, 72]
```

2026-12-28 72 → 2027-01-01 72（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ba9aca732a0e` · [字段定义](../../DATASET.md)*
