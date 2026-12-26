# QVQZZZ/HeFlwr

⭐ 127 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/QVQZZZ/HeFlwr) · [官网](https://pypi.org/project/heflwr/) · 个人维护 · 中文 README

**面向异构设备联邦学习研究的框架**

HeFlwr 是一个联邦学习框架，用于在真实环境中部署联邦学习并研究系统异构性问题。它可根据客户端算力与存储差异定制模型（通过结构化剪枝模块 heflwr.nn 构建保留率可调的网络），并使用 heflwr.monitor 监控训练过程中设备的 CPU、内存、网络流量与功耗等资源占用。接口与 PyTorch、Flower 保持兼容或相似，模块可扩展或覆写；内置 FedAvg、HeteroFL、FedRolex、FjORD 等基线的统一实现与命令行实验脚本，通过 pip 安装，依赖 PyTorch、Flower、Psutil。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于子集层的结构化剪枝网络构建（SSConv2d/SSLinear，保留率逐层可调）
- 客户端资源监控：CPU、内存、网络流量、功耗，支持本地文件与 Prometheus 方式
- 内置 HeteroFL、FedRolex、FjORD、MFL 等异构联邦学习基线及统一实验设置
- 接口兼容 PyTorch 与 Flower，模块可按需扩展或覆写

## 适用场景

- 在真实设备上部署联邦学习并监控各客户端资源占用
- 复现或对比异构联邦学习算法（如 FedRolex、FjORD）
- 为不同算力设备定制剪枝后的模型结构
- 在 Mnist/Cifar10 等数据集上按超参数快速跑基线实验

## 场景标签

`模型训练` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: HeFlwr is a framework for deploying federated learning in real-world environments.
> L27: - Clean interfaces: The design philosophy of HeFlwr is not to introduce additional learning costs. Its interfaces a
> L29: - Resource monitoring: HeFlwr is designed for real environments. Developers can easily deploy federated learning am

## 星数曲线

```mermaid
xychart-beta
    title "QVQZZZ/HeFlwr 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-26"]
    y-axis "stars" 126 --> 128
    line [127, 127]
```

2026-12-16 127 → 2026-12-26 127（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ffb72a4b1467` · [字段定义](../../DATASET.md)*
