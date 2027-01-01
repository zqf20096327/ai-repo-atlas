# scooter-lacroix/Stan-s-ML-Stack

⭐ 56 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/scooter-lacroix/Stan-s-ML-Stack) · 个人维护

**AMD GPU 上本地 AI/ML 工具栈的安装与性能管理 CLI**

Rust 编写的 CLI/TUI 安装器与性能面板，面向消费级 AMD Radeon GPU（RDNA 2-4）用户，用于安装、更新和维护 ROCm 及 ML 组件。扫描已装组件、生成变更计划供预览、安装 PyTorch/ONNX Runtime/vLLM/ComfyUI/DeepSpeed 等并验证环境；含硬件自动检测、manifest 信任模型、验证分级（validated/candidate/experimental/blocked）、故障隔离与修复能力，以及跨软件更新的前后性能对比面板。Linux 为主平台，Windows 构建为 alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 变更前预览（--scan-only）与更新计划器，按风险级别排序执行
- Rusty Llama：强制的 HIP/ROCm 隔离式 llama.cpp 运行时（禁用 CUDA/Vulkan/Metal）
- TUI 性能面板跟踪软件更新前后的性能差异
- RCCL 多 GPU 探针与按指纹触发的修复 overlay 机制

## 适用场景

- 在 Radeon RX 7000/9000 系显卡上一键搭建 PyTorch ROCm 环境
- 管理本地 LLM 推理组件（llama.cpp/vLLM）的安装与更新
- 多 GPU ROCm 环境的 RCCL 通信故障诊断与修复
- 对比驱动/组件升级前后 GPU 性能变化

## 场景标签

 · 领域:机器学习基础设施/环境管理

## 证据(README 行号)

> L3: **Set up and maintain local AI tools on AMD GPUs.**
> L5: Rusty Stack helps you see what's already installed, plan changes to your ROCm
> L36: - **AMD GPU setup**: ROCm and ML component workflows for Radeon systems; check support for your hardware and compon

## 星数曲线

```mermaid
xychart-beta
    title "scooter-lacroix/Stan-s-ML-Stack 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-01"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-12-27 56 → 2027-01-01 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1b8ada9c77b4` · [字段定义](../../DATASET.md)*
