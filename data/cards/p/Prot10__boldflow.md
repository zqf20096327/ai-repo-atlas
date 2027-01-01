# Prot10/boldflow

⭐ 4 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Prot10/boldflow) · [官网](https://prot10.github.io/boldflow/) · 组织维护

**从 EEG 生成式重建 fMRI 功能连接的 PyTorch 模型**

BOLDFlow 的官方 PyTorch 实现，为 ICLR 2027 论文代码。模型以条件流匹配训练，从 32 秒 EEG 窗口学习区域 BOLD 活动的条件分布并采样轨迹，再从样本计算功能连接矩阵；编码部分融合预训练 REVE 编码器与多尺度谱编码器，采样经 50 步 Euler 积分，四体素重叠块平均成轨迹。以 uv 管理依赖，读取 NeuroBOLT 与 OpenNeuroSleep 数据集，提供训练、评估脚本与 Python 调用接口，按论文五折被试划分训练。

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

- 条件流匹配从 EEG 采样 BOLD 轨迹并计算功能连接矩阵
- 预训练 REVE 编码器与多尺度谱编码器融合的 EEG 嵌入
- 提供 train.py/evaluate.py 五折被试划分训练与多种子重复
- Python API 直接加载 BoldFlow 模型推理

## 适用场景

- 在 NeuroBOLT 数据上复现论文的 EEG 到 fMRI 连接重建实验
- 在 OpenNeuroSleep 睡眠数据上按 configs/sleep.yaml 训练
- 通过 Python API 用checkpoint对 EEG 窗口生成连接估计

## 场景标签

 · 领域:神经科学/深度学习科研

## 证据(README 行号)

> L19: Official PyTorch implementation of BOLDFlow. One EEG window is compatible with many fMRI signals, and their average
> L26:  A velocity field moves the starting points until the two regions are correlated 3. Let the regions shape each othe
> L34: git clone https://github.com/Prot10/boldflow.git

## 星数曲线

```mermaid
xychart-beta
    title "Prot10/boldflow 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4464f3b7711e` · [字段定义](../../DATASET.md)*
