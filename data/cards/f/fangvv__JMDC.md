# fangvv/JMDC

⭐ 26 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/fangvv/JMDC) · [官网](https://fangvv.github.io/JMDC/) · 个人维护

**边缘-云 DNN 协同推理系统的论文源码**

JMDC 论文的源码实现：将 DNN 在中间层解耦，边缘设备与云服务器通过 TCP socket 分段执行推理。核心机制包括逐层执行接口（forward 指定起止层）、注意力机制筛选重要通道与中间输出区域、可配置位宽的量化模块降低传输位数，并按延迟/精度需求自适应确定分割点。支持 AlexNet 与 VGG16 逐层模型，基于 CIFAR-10 数据集与 Raspberry Pi 4B 实验，提供云服务器、边缘客户端与独立精度评估三个脚本。依赖 PyTorch/NumPy/torchvision，需自行准备数据集与预训练模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐层执行接口支持边缘-云端灵活分割（startLayer/endLayer）
- 量化模块对中间特征做可配置位宽压缩以降低传输开销
- 基于分区向量自动决定本地执行与云端卸载的层
- 提供云服务器、边缘客户端与独立精度评估脚本

## 适用场景

- 复现论文中边缘-云协同推理的实验结果
- 研究 DNN 分割点选择与中间特征量化传输
- 在树莓派等边缘设备上搭建分层推理原型

## 场景标签

 · 领域:边缘计算/分布式推理

## 证据(README 行号)

> L7: This is the source code for our paper: **JMDC: A Joint Model and Data Compression System for Deep Neural Networks Co
> L8: > Deep Neural Networks (DNNs) have shown exceptional promise in providing Artificial Intelligence (AI) to many compu

## 星数曲线

```mermaid
xychart-beta
    title "fangvv/JMDC 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-03 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ba6a0e761084` · [字段定义](../../DATASET.md)*
