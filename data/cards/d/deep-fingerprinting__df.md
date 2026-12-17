# deep-fingerprinting/df

⭐ 207 · Python · 推送 2026-12-15 · [GitHub](https://github.com/deep-fingerprinting/df) · [官网](https://github.com/deep-fingerprinting/df) · 组织维护

**复现 ACM CCS2018 网站指纹识别 DF 模型的代码与数据集**

发布用于演示 DF（Deep Fingerprinting）模型并复现 ACM CCS2018 论文结果的开源代码与数据集。模型基于 CNN/Keras，对 Tor 网站流量序列做封闭世界与开放世界两类评估，覆盖无防御、WTF-PAD、Walkie-Talkie 三种场景。数据集经序列化存放于 Google Drive，需下载后置于指定目录；训练产出的模型自动保存为 h5 文件，评估输出含 TP/FP/TPR/FPR/精度/召回等指标并绘制 ROC 曲线。README 标注为实验性、仅限研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供封闭世界三组评估脚本（NoDef/WTFPAD/WalkieTalkie）
- 开放世界含训练与评估两部分，模型保存为 h5、结果输出 CSV
- 发布三套流量轨迹数据集并给出 pickle 数据格式说明
- 支持 top-2 预测与 ROC/Precision-Recall 曲线绘制

## 适用场景

- 复现论文中的网站指纹攻击实验结果
- 在自己的 Tor 流量数据上训练与评估 DF 分类模型
- 研究 WTF-PAD、Walkie-Talkie 等防御对分类性能的影响

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L4: The source code and dataset are used to demonstrate the DF model, and reproduce the results of the ACM CCS2018 paper
> L9: Deep Fingerprinting: Undermining Website Fingerprinting Defenses with Deep Learning.
> L16: # Closed-World Evaluation

## 星数曲线

```mermaid
xychart-beta
    title "deep-fingerprinting/df 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 206 --> 208
    line [207, 207]
```

2026-12-16 207 → 2026-12-17 207（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4953399a31bc` · [字段定义](../../DATASET.md)*
