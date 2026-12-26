# leondavi/NErlNet

⭐ 54 · Rust · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/leondavi/NErlNet) · [官网](https://leondavi.github.io/NErlNet/) · 个人维护

**在 IoT/边缘设备上研究部署分布式与联邦学习的框架**

Nerlnet 是面向 IoT 与边缘设备的分布式机器学习开源框架：用户用 dc/conn/exp 三个 JSON 描述集群（设备、数据源、路由器、客户端与神经网络 worker），框架将其部署到单机或多设备，流式传输数据，在各 worker 上训练与预测，并输出 loss、准确率、吞吐与丢包等统计。通信层基于 Erlang/OTP（每个实体为 Cowboy HTTP 服务器），worker 通过 NIF 调用 libtorch 或 ONNX Runtime；实验由 NerlWorld/NerlDesigner 桌面应用、Python API 或 Jupyter 驱动。支持 macOS 与 Ubuntu/Debian，经一行安装脚本或源码构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置联邦学习策略：FedAvg/FedProx/FedAdam、Byzantine 鲁棒聚合、差分隐私、非 IID 划分
- libtorch 与 ONNX Runtime 双后端，覆盖 CPU/CUDA/MPS/CoreML
- 网络仿真为一等实验变量：链路延迟、抖动、带宽、丢失与路由策略
- NerlDesigner/NerlWorld 桌面应用提供集群设计、运行监控与结果对比

## 适用场景

- 在真实边缘设备上做联邦学习实验而非纯仿真
- 评估不同网络条件（延迟/丢包/带宽）对分布式训练的影响
- 通过 Python API 或 Jupyter 编排集群实验并导出统计结果
- 在多台设备上部署推理与训练 worker 并集中监控

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L28: Nerlnet is an open-source framework for **researching and deploying distributed machine learning
> L34: The communication layer is written in **Erlang/OTP** (every entity is an HTTP server on
> L35: Cowboy), workers run **libtorch** or **ONNX Runtime** through

## 星数曲线

```mermaid
xychart-beta
    title "leondavi/NErlNet 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-11-27 54 → 2026-12-26 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `946e3d2540b4` · [字段定义](../../DATASET.md)*
