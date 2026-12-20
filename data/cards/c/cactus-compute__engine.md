# cactus-compute/engine

⭐ 6,212 · C++ · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/cactus-compute/engine) · [官网](https://cactuscompute.com) · 个人维护

**面向 Rust 开发者的 XLA/PJRT 编译型机器学习训练与推理框架**

Jacobi 是一个以 Rust 编写的机器学习框架，通过 XLA/PJRT 编译到 CPU、GPU（CUDA、ROCm）和 TPU，并在 Apple Silicon 上提供原生 AMX/SME2 与 Metal 加速。API 仿 PyTorch 风格，可与 Hugging Face、ONNX、Safetensors、NumPy、Candle 集成。仓库由原 Cactus 推理引擎转型为聚焦 Rust 全流程训练，内置面向大规模 MoE 训练的 EfficientAdamW 优化器，以 cargo crate 形式分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 经 XLA/PJRT 编译支持 CPU/GPU（CUDA、ROCm）/TPU 及 Apple Silicon AMX/SME2/Metal
- 提供 EfficientAdamW，声称削减约 99% 优化器状态并压缩 DP AllReduce 流量
- 与 Hugging Face、ONNX、Safetensors、NumPy、Candle 生态集成
- 提供基准测试方法、可复现命令及 llms.txt 供 AI 助手读取

## 适用场景

- 在 Rust 项目中进行模型训练与推理
- 在多节点 RDMA 环境下训练 100B+ MoE 模型
- 需要引用并可复现基准实验的科研训练工作流

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: A machine learning framework for Rust compiled via XLA/PJRT to CPUs, GPUs (CUDA, ROCm), and TPUs, with native AMX/S
> L18: This repository has transitioned from the Cactus inference engine to full machine learning training in Rust, open-s
> L52: Jacobi ships (`EfficientAdamW`) for memory- and communication-bound training (such as 100B+ MoE models over multi-n

## 星数曲线

```mermaid
xychart-beta
    title "cactus-compute/engine 星数(近 18 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 6195 --> 6213
    line [6199, 6200, 6199, 6201, 6200, 6199, 6196, 6199, 6200, 6199, 6203, 6206, 6207, 6208, 6209, 6210, 6211, 6212]
```

2026-11-21 6,199 → 2026-12-20 6,212（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `973156730e0e` · [字段定义](../../DATASET.md)*
