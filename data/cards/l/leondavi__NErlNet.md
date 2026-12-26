# leondavi/NErlNet

⭐ 54 · Rust · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/leondavi/NErlNet) · [官网](https://leondavi.github.io/NErlNet/) · 个人维护

**在 IoT/边缘设备上部署分布式与联邦学习实验的框架**

Erlang/OTP 实现通信层（每个实体是 Cowboy HTTP 服务），worker 通过 NIF 调用 libtorch 或 ONNX Runtime 执行训练与预测；实验用三个 JSON 文件描述，配套 NerlDesigner 设计集群、NerlWorld 运行监控与对比结果，并提供 Python API 与 Jupyter 控制。内置联邦策略（FedAvg/FedProx/Krum 等）、差分隐私、非 IID 划分与网络仿真（延迟/抖动/丢包）。支持 macOS 与 Linux（x86_64/aarch64），一行脚本安装到用户目录。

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

- 内置 FedAvg、FedProx、FedBuff 等联邦策略与 Byzantine-robust 聚合
- 支持网络仿真与 per-link 统计，使网络成为实验变量
- libtorch（CPU/CUDA/MPS）与 ONNX Runtime（CPU/CoreML/CUDA）双后端
- NerlDesigner/NerlWorld 桌面应用与 Python API/Jupyter 三种驱动方式

## 适用场景

- 在真实边缘设备集群上做联邦学习实验
- 研究网络延迟与丢包对分布式训练的影响
- 用 Jupyter 脚本化控制分布式训练与预测流程

## 场景标签

`模型训练` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L28: Nerlnet is an open-source framework for **researching and deploying distributed machine learning
> L34: The communication layer is written in **Erlang/OTP** (every entity is an HTTP server on
> L46: - **Federated learning built in.** Strategies, privacy, compression, topologies and non-IID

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e31abff72400` · [字段定义](../../DATASET.md)*
