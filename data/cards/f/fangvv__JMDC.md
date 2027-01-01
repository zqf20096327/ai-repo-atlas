# fangvv/JMDC

⭐ 26 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/fangvv/JMDC) · [官网](https://fangvv.github.io/JMDC/) · 组织维护 · 中文 README

**论文源码：边缘-云协同的 DNN 模型与数据联合压缩推理系统**

发表于 JPDC 期刊论文的源码实现：将 AlexNet/VGG16 按层切分到边缘设备与云服务器协同推理，用注意力机制筛选重要模型通道与中间输出区域，配合可配置位宽的量化压缩降低传输开销，并根据延迟/精度需求自适应确定分割点。提供云服务器与边缘客户端两端的 TCP 通信代码，基于 CIFAR-10 数据集评估准确率与延迟，实验硬件为 Raspberry Pi 4B。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AlexNet/VGG16 逐层执行接口（startLayer/endLayer 分割推理）
- 可配置位宽的中间特征量化/反量化压缩模块
- 云服务器与边缘客户端通过 TCP socket 协同完成推理
- 提供独立脚本在全量 CIFAR-10 测试集上评估准确率

## 适用场景

- 复现论文中边缘-云 DNN 分割推理实验
- 研究 DNN 模型分割与中间数据压缩策略
- 在树莓派等边缘设备上测试低延迟协同推理

## 场景标签

`模型量化` `推理引擎` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: This is the source code for our paper: **JMDC: A Joint Model and Data Compression System for Deep Neural Networks Co
> L6: > Deep Neural Networks (DNNs) have shown exceptional promise in providing Artificial Intelligence (AI) to many compu
> L23: Each model supports per-layer execution via a custom `forward(x, startLayer, endLayer, isTrain)` method, enabling f

## 星数曲线

```mermaid
xychart-beta
    title "fangvv/JMDC 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-02 26 → 2027-01-01 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e669abe199bd` · [字段定义](../../DATASET.md)*
