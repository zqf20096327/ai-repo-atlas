# leondavi/NErlNet

⭐ 54 · Rust · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/leondavi/NErlNet) · [官网](https://leondavi.github.io/NErlNet/) · 组织维护

**面向研究者的 IoT/边缘分布式与联邦学习框架**

基于 Erlang/OTP 的分布式机器学习框架：用户以三个 JSON 文件描述集群（设备、数据源、路由器、客户端及所承载的神经网络 worker），框架在单机或多机部署，通过 libtorch 或 ONNX Runtime worker 进行训练与预测，并报告逐 worker/逐链路的 loss、accuracy、吞吐与丢包统计。内置 FedAvg、FedProx、Krum 等联邦策略、差分隐私与压缩更新，支持网络仿真（延迟、抖动、带宽、丢包）。通过 Python API、Jupyter 或 NerlWorld/NerlDesigner 桌面应用驱动；仅支持 Linux 与 macOS。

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

- 以 JSON 声明集群拓扑与联邦策略（FedAvg/FedProx/FedAdam、Krum 等鲁棒聚合）
- libtorch 与 ONNX Runtime 双推理/训练后端，覆盖 CPU、CUDA、MPS、CoreML
- 网络仿真为一等实验变量：逐链路延迟/抖动/带宽/丢包与 FP16/bfloat16/int8 量化传输
- Python ApiServer 与 Jupyter 全程控制，桌面应用 NerlDesigner/NerlWorld 设计与监控

## 适用场景

- 在真实边缘设备上研究联邦学习在网络延迟与丢包条件下的表现
- 教学场景中让学生先在笔记本单机运行再扩展到教室设备集群
- 为传感器、摄像头、机器人等设备群原型化端上学习并评估链路规模

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L24: Nerlnet is an open-source framework for **researching and deploying distributed machine
> L31: Cowboy), the workers run **libtorch** or **ONNX Runtime**
> L43: - **Federated learning built in.** Strategies, privacy, compression, topologies and non-IID

## 星数曲线

```mermaid
xychart-beta
    title "leondavi/NErlNet 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-11-25 54 → 2026-12-24 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e452485f06f7` · [字段定义](../../DATASET.md)*
