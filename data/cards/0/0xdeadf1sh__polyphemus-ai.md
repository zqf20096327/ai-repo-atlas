# 0xdeadf1sh/polyphemus-ai

⭐ 94 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/0xdeadf1sh/polyphemus-ai) · 个人维护

**1型糖尿病患者训练测试35个血糖预测模型的模型园**

在两套测试集（作者本人150天 CGM/胰岛素/饮食记录与公开 MetaboNet 数据集）上训练和测试 35 个血糖预测模型，覆盖基线、经典方法、深度学习与基础模型。核心 T1DMAI 模型为 31k 参数 encoder-only transformer，输出未来 2 小时 7 分位预测，先在合成数据上预训练再加 LoRA 适配器。模型与数据集发布在 Hugging Face，输出 ExecuTorch/LiteRT 格式可部署到手机。声明仅限研究用途，非医疗器械、未做临床验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35 个血糖预测模型的统一基准：30/60/90/120 分钟视界，RMSE+Wilcoxon 显著性+临床误差网格
- 自研 T1DMAI D16 模型：合成数据预训练+3771 参数 LoRA 适配器，输出分位区间
- 模型以 ExecuTorch/XNNPACK fp32 程序发布，可在手机端运行
- 个人 CGM 数据集以 CC0 公开发布于 Hugging Face

## 适用场景

- 复现或扩展血糖预测模型的基准对比
- 下载现成的血糖预测模型用于研究
- 在 Android 端运行血糖预测模型（配合 polyphemus-android）

## 场景标签

`模型评测` `微调` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L24: polyphemus-ai trains and tests 35 blood glucose forecasters, from persistence to foundation models, on
> L28: The T1DMAI model itself is a small transformer that forecasts glucose 2 hours ahead. It comes in
> L137: |Runtime|ExecuTorch or LiteRT, on the phone in polyphemus-android|

## 星数曲线

```mermaid
xychart-beta
    title "0xdeadf1sh/polyphemus-ai 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 89 --> 95
    line [90, 91, 93, 94, 94]
```

2026-12-14 90 → 2027-01-02 94（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c8229ed94e3d` · [字段定义](../../DATASET.md)*
