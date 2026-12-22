# nisarnabeel/Multi-Modal-and-Distributed-mmWave-ISAC-Datasets-for-Human-Sensing

⭐ 23 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/nisarnabeel/Multi-Modal-and-Distributed-mmWave-ISAC-Datasets-for-Human-Sensing) · 组织维护

**毫米波 ISAC 人体感知数据集及配套训练评估框架**

为 mmHSense 多模态毫米波 ISAC 数据集提供即插即用的 PyTorch 训练与评估框架，覆盖手势识别、姿态估计、定位与步态识别六类任务。提供 requirements.txt 依赖安装、config.yaml 数据集选择与训练超参配置、单一入口 main.py 训练流程；内置通用 ResNet18 骨干网络、分类与回归损失、分层 80/10/10 划分及最佳验证精度检查点，定位与步态数据集支持可选背景扣除。数据需从 IEEE DataPort 或 Zenodo 下载，以 CC BY 4.0 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个毫米波数据集覆盖手势/姿态/定位/步态四类任务
- 通用 ResNet18 骨干，弹性输入通道适配全部数据集
- config.yaml 一处切换数据集与训练超参
- 可选背景扣除支持定位与步态识别

## 适用场景

- 基于毫米波雷达数据训练手势识别模型
- 复现或对比 ISAC 人体感知研究方法
- 教学场景演示毫米波感知数据加载与训练流程

## 场景标签

 · 领域:无线感知/科研数据集

## 证据(README 行号)

> L5: A PyTorch framework for training and evaluating deep learning models on mmWave ISAC datasets, covering gesture recog
> L13: |Name|Task|Type|

## 星数曲线

```mermaid
xychart-beta
    title "nisarnabeel/Multi-Modal-and-Distributed-mmWave-ISAC-Datasets-for-Human-Sensing 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-10", "2026-12-22"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-23 22 → 2026-12-22 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `103ef0f581fd` · [字段定义](../../DATASET.md)*
