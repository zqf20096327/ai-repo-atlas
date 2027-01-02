# Amirzamani1l/eegkit

⭐ 6 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Amirzamani1l/eegkit) · 个人维护

**面向研究者的 EEG 运动想象分类工具包**

基于 Python 的 EEG 信号处理与左右手运动想象分类研究项目，构建于 MNE、NumPy、SciPy、scikit-learn 与 PyTorch 之上。提供 CSP+LDA 经典基线、EEGNet 深度学习模型、分层 5 折交叉验证、PSD 信号可视化，以及将预测映射为虚拟球运动的 Pygame 演示。数据使用公开 PhysioNet 数据集并经 MNE 自动下载。项目仅支持预录数据，不支持实时 EEG 头环连接，明确说明不用于医疗或临床用途。附波斯语文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CSP+LDA 经典基线与 PyTorch 实现的 EEGNet 深度学习模型
- 分层 5 折交叉验证与防数据泄漏的试验级切分评估
- PhysioNet 数据集经 MNE 自动下载，含合成数据快速启动脚本
- Pygame 交互演示：滑动窗口预测经指数平均平滑后驱动虚拟球

## 适用场景

- 复现或学习左右手运动想象的 EEG 分类流程
- 教学演示 BCI 概念而无需真实 EEG 设备
- 对 PhysioNet 运动想象数据集做 PSD 分析与基线实验

## 场景标签

`科研工具` `教程课程` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: EEGKit is a Python-based research project for processing and classifying electroencephalography (EEG) signals, with
> L37: |Motor Imagery|Left/right fist imagery classification|
> L39: |EEGNet|Deep learning model implemented with PyTorch|

## 星数曲线

```mermaid
xychart-beta
    title "Amirzamani1l/eegkit 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2027-01-01 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e87a67fd3d92` · [字段定义](../../DATASET.md)*
