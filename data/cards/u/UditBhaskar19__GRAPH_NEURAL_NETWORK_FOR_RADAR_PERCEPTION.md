# UditBhaskar19/GRAPH_NEURAL_NETWORK_FOR_RADAR_PERCEPTION

⭐ 10 · Jupyter Notebook · 推送 2026-02-14 · [GitHub](https://github.com/UditBhaskar19/GRAPH_NEURAL_NETWORK_FOR_RADAR_PERCEPTION) · 个人维护

**用消息传递 GNN 处理雷达点云，输出聚类与目标分类预测**

基于 PyTorch/PyTorch Geometric 的研究项目，将雷达测量点云表示为图，通过消息传递 GNN 一次执行多任务：测量偏移预测与链接预测用于类 DBSCAN 聚类、节点分割、目标分类（车辆/行人/两轮车等）。预处理含 10 帧滑窗、坐标变换、自车运动补偿与 ROI 过滤；使用 RadarScenes 数据集训练，README 给出测试集各类别精确率/召回率并提供训练好的模型权重文件夹与运行说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单模型多任务：偏移预测、链接预测、节点分割、目标分类
- 图表示处理稀疏无序雷达点云，替代体素化+CNN 路线
- 滑窗积累、自车运动补偿、ROI 过滤的预处理流水线
- 提供模型权重与预测可视化输出

## 适用场景

- 对车载雷达点云做目标聚类与分类研究
- ADAS/自动驾驶感知流水线中的雷达跟踪假设初始化
- 学习 GNN 在稀疏点云上的建图与消息传递实现

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L17: Thus, this project proposes a deep-learning-based transformation of radar point cloud to enable the use of DBSCAN-l
> L19: In summary, **given as input the radar measurements**. The **following task are performed** using deep learning:
> L110: RadarScenes dataset is used in this project

## 星数曲线

```mermaid
xychart-beta
    title "UditBhaskar19/GRAPH_NEURAL_NETWORK_FOR_RADAR_PERCEPTION 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ed29e205128c` · [字段定义](../../DATASET.md)*
