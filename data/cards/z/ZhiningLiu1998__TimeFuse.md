# ZhiningLiu1998/TimeFuse

⭐ 34 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ZhiningLiu1998/TimeFuse) · [官网](https://arxiv.org/pdf/2505.18442) · 个人维护

**面向研究者的样本级自适应多模型时间序列预测融合框架**

基于 thuml/Time-Series-Library 实现的集成式时间序列预测框架：对输入序列提取元特征，训练融合模型在样本级别动态组合多个基础模型（深度学习与传统统计方法）的预测。工作流为：训练基础模型→提取元特征→训练融合模型→评估对比，通过示例 notebook 提供逐步指引。数据集、预训练 checkpoint 与元训练数据约 2.8 GB，需从 Google Drive 下载，不在仓库内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 样本级自适应融合多个基础模型的预测结果
- 框架与模型无关，可接入深度学习与传统统计方法
- 基于 Time-Series-Library 的模型集合与训练配置
- 提供完整实验流程的示例 notebook 与默认配置

## 适用场景

- 对时间序列预测任务做多模型集成以利用不同模型的互补性
- 复现 ICML'25 论文中的融合预测实验
- 在自己的时间序列数据上训练并评估融合模型

## 场景标签

 · 领域:机器学习/时间序列预测

## 证据(README 行号)

> L3: **TimeFuse is an ensemble time series forecasting framework that adaptively fuses multiple models at the sample leve
> L4: We extract the meta-features of the input time series and use them to learn a fusion model that dynamically combines

## 星数曲线

```mermaid
xychart-beta
    title "ZhiningLiu1998/TimeFuse 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-10 34 → 2026-12-12 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ff3c1fe077bb` · [字段定义](../../DATASET.md)*
