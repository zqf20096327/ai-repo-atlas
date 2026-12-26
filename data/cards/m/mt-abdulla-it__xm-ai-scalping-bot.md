# mt-abdulla-it/xm-ai-scalping-bot

⭐ 3 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/mt-abdulla-it/xm-ai-scalping-bot) · [官网](https://portfolio-mt-abdulla-it.vercel.app/) · 个人维护

**面向 MetaTrader 5 外汇/多资产高频剥头皮的 ONNX 机器学习交易机器人**

运行于 MetaTrader 5 终端的自动化剥头皮交易系统（MQL5 Expert Advisor），覆盖 30 个品种（外汇直盘/交叉盘、股指、加密货币、黄金）。核心机制：Kaufman 效率比过滤噪音行情后，由内嵌 ONNX 随机森林模型（9 特征、5 折交叉验证准确率 67.46%）对每笔交易做概率门控。内置回撤熔断、单笔硬亏损上限、反马丁格尔等 5 层风控。支持 Ubuntu Wine 自动部署脚本与 Windows 手动安装，MQL5 源码需经 MetaEditor 编译，许可为 CSL-1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MQL5 EA 内嵌 ONNX 推理，无外部 socket 延迟
- 9 特征随机森林模型，ONNX Opset 12 FP32 格式，MT5 运行时零 Python 依赖
- 5 层风控：回撤熔断、硬亏损盾、StopLevel 回退、反马丁格尔等
- 交易日志驱动的自动重训练流水线（make retrain-status）

## 适用场景

- 在 XM 券商 MT5 账户上运行多资产剥头皮策略
- 用 ONNX 模型过滤交易信号后自动执行
- 在 Ubuntu VPS 上通过 Wine 无头部署 MT5 守护进程

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L20: > An enterprise-grade, high-frequency scalping Expert Advisor (EA) combining quantitative technical analysis with m
> L78: - **🧠 Native Embedded ONNX Inference**: Zero external socket latency—model evaluates inputs directly inside the MT5
> L212: * **Out-of-Fold Prediction Accuracy**: **67.46% (+/- 2.12%)**

## 星数曲线

```mermaid
xychart-beta
    title "mt-abdulla-it/xm-ai-scalping-bot 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9983295626da` · [字段定义](../../DATASET.md)*
