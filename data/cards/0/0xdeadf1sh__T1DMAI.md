# 0xdeadf1sh/T1DMAI

⭐ 89 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/0xdeadf1sh/T1DMAI) · 个人维护

**1 型糖尿病血糖预测模型的模型动物园与基准评测**

作者在自身 115 天 CGM 数据与公开 MetaboNet 数据集上训练并测试多种血糖预测模型，包括 35 个模型清单（基线、经典方法、深度模型、时序基础模型）与自研 31k 参数 encoder-only transformer D16（DILATE/MSE 两种损失，可加 3771 参数 LoRA 适配器微调）。评测按 30-120 分钟预测窗口输出 RMSE、Wilcoxon 显著性、低血糖检出率与 DTS/Clarke/CG-EGA 临床误差网格。声明仅供研究与教学，非医疗器械、未经临床验证，不得用于医疗决策或胰岛素剂量调整。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 35 个模型的统一基准：基线、经典 ML、深度模型、时序基础模型（zero-shot 与微调）
- 自研 D16 transformer（31k 参数）合成数据训练 + LoRA 微调，输出未来 2 小时 7 分位预测
- 在自有手机应用 T1DMDROID 上以 ExecuTorch/LiteRT 运行
- 评测含 RMSE、Wilcoxon 检验、低血糖检出 MCC 与三种临床误差网格

## 适用场景

- 研究血糖预测模型在不同数据集上的横向比较
- 复现或扩展时序基础模型在血糖预测上的 zero-shot 与微调评测
- 参考 LoRA 适配器在小型时序模型上的训练做法

## 场景标签

`模型评测` `微调` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L6: This repo is a zoo. Here I train & test many blood glucose forecasting models (including my own)
> L103: |T1DMAI D16 DILATE and D16 MSE|T1DMAI|31k parameters. Glucose, carbs and insulin.|
> L118: |Output|7 quantiles (5% to 95%) for every 5 minute step of the next 2 hours|

## 星数曲线

```mermaid
xychart-beta
    title "0xdeadf1sh/T1DMAI 星数(近 11 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-28", "2026-12-09"]
    y-axis "stars" 7 --> 96
    line [14, 22, 23, 62, 78, 83, 85, 87, 88, 89, 89]
```

2026-11-10 14 → 2026-12-09 89（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `b1e044493c4d` · [字段定义](../../DATASET.md)*
