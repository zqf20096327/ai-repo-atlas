# Wy66wy/ml-vs-garch-volatility

⭐ 9 · Python · 推送 2026-12-15 · [GitHub](https://github.com/Wy66wy/ml-vs-garch-volatility) · 个人维护

**ML 与 GARCH 波动率预测的样本外对比研究（10 只 ETF）**

一个研究型项目：对 10 只跨资产类别 ETF 的日波动率做样本外预测对比，比较 EWMA、GARCH 族、HAR/HAR-X 与梯度提升、随机森林、LSTM。评估用 QLIKE 损失、Diebold-Mariano 检验、模型置信集与 1% VaR 回测，代理变量采用 Garman-Klass 区间估计加隔夜收益。工程上提供 volforecast 包、缓存式流水线、14 个自动化测试；数据来自 EOD Historical Data，需 API token，因数据许可结果文件不入库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化计量模型与 ML/深度学习模型的样本外对比协议
- QLIKE 损失 + Diebold-Mariano 检验 + 模型置信集 + VaR 回测
- Garman-Klass 加隔夜收益的波动率代理，并以平方收益复核
- 缓存式流水线与含数据泄漏检验的 14 个自动化测试

## 适用场景

- 复现跨资产波动率预测对比实验
- 为波动率建模选择评估损失函数与基准
- 学习 walk-forward 滚动重估与时间序列数据泄漏防范

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: A research-grade comparison of structured econometric volatility models (EWMA, GARCH, HAR) with machine-learning mod
> L41: All results are out of sample. The full results, tables and figures are produced by the pipeline below but are not 
> L48: - 14 automated tests, including tests that alter future data and confirm that no feature, machine-learning forecast

## 星数曲线

```mermaid
xychart-beta
    title "Wy66wy/ml-vs-garch-volatility 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-30 4 → 2027-01-02 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c04377721642` · [字段定义](../../DATASET.md)*
