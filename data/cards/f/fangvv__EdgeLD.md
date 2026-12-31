# fangvv/EdgeLD

⭐ 17 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/fangvv/EdgeLD) · [官网](https://fangvv.github.io/EdgeLD/) · 个人维护 · 中文 README

**在边缘设备集群上分布式执行 DNN 推理的研究框架代码**

论文《EdgeLD: Locally Distributed Deep Learning Inference on Edge Device Clusters》（IEEE HPCC 2020）的源码实现。框架将 VGG 等模型按层切分，依据各设备的计算能力与网络带宽做剖析并平衡负载分配，通过层融合降低设备间中间数据交换的通信开销；采用 NameNode/DataNode 主从结构、基于 TCP socket 传输序列化张量，包含四种执行场景。依赖 PyTorch 与 NumPy，需在多个边缘设备上部署运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按计算能力与带宽联合剖析的模型划分方案
- 层融合降低设备间通信开销
- NameNode/DataNode 主从架构，TCP socket 传输张量
- 含四种执行场景（全量交换到多层差分交换）

## 适用场景

- 在 2-4 台边缘设备组成的局域网集群上分布式运行 VGG 推理
- 复现论文的模型划分与层融合实验
- 研究边缘集群上 DNN 推理负载均衡策略

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: > Deep Neural Networks (DNN) have been widely used in a large number of application scenarios. However, DNN models a
> L51: The master node that drives distributed inference. For each partition stage (bounded by maxpool layers), it partiti
> L61: Deploy on multiple edge devices in the same LAN. Configure IP addresses and ports in `network_op.py`, set the node 

## 星数曲线

```mermaid
xychart-beta
    title "fangvv/EdgeLD 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b7530319ac88` · [字段定义](../../DATASET.md)*
