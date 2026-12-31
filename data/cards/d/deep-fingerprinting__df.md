# deep-fingerprinting/df

⭐ 206 · Python · 推送 2026-12-15 · [GitHub](https://github.com/deep-fingerprinting/df) · [官网](https://github.com/deep-fingerprinting/df) · 组织维护

**复现 ACM CCS2018 网站指纹攻击论文的代码与数据集**

发布 Deep Fingerprinting（DF）模型的源代码与流量数据集，用于演示 DF 模型并复现 2018 年 ACM CCS 论文结果。提供闭世界（非防御、WTF-PAD、Walkie-Talkie）与开放世界两类评估脚本，数据集以 pickle 序列化托管于 Google Drive，训练后的模型保存为 .h5 文件，评估输出 TP/FP/TPR/FPR/Precision/Recall 等指标 CSV，可绘制 ROC 与 PR 曲线。声明仅供研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 包含闭世界与开放世界评估的训练/评测脚本
- 发布非防御、WTF-PAD、Walkie-Talkie 三套流量数据集（Google Drive 托管）
- 评估自动输出含 TPR/FPR/Precision/Recall 的 CSV 指标
- 训练模型保存为 .h5 文件

## 适用场景

- 复现论文中的网站指纹攻击实验结果
- 获取 Tor 流量分类研究的训练数据集
- 在 WTF-PAD 与 Walkie-Talkie 防御场景下评估分类性能

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L4: The source code and dataset are used to demonstrate the DF model, and reproduce the results of the ACM CCS2018 paper
> L18: We publish the datasets of web traffic traces produced for the closed-world evaluations on non-defended, WTF-PAD an
> L94: ### Training the WF classifier

## 星数曲线

```mermaid
xychart-beta
    title "deep-fingerprinting/df 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-28", "2026-12-31"]
    y-axis "stars" 205 --> 208
    line [207, 206, 206]
```

2026-12-16 207 → 2026-12-31 206（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2df82d142018` · [字段定义](../../DATASET.md)*
