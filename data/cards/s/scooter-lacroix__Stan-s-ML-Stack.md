# scooter-lacroix/Stan-s-ML-Stack

⭐ 56 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/scooter-lacroix/Stan-s-ML-Stack) · 个人维护

**AMD/ROCm 消费级 GPU 的 Rust CLI/TUI ML 环境安装器与性能面板**

面向 AMD GPU 的机器学习环境安装器，以 Rust CLI/TUI 交付，替代原有的 shell 脚本与 Python UI。通过 ROCm/HIP 提供 CUDA 兼容路径，自动检测硬件并安装 PyTorch、ONNX Runtime、Flash Attention、vLLM、DeepSpeed、ComfyUI 等组件，内置多 GPU RCCL 故障探测与修复、组件风险分级与失败隔离，附带性能对比 dashboard。硬件要求 AMD RX 5000 系列及以上，OS 为 Ubuntu 22.04+；Windows 支持处于 ALPHA 测试阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- cargo install 一键安装，交互式 TUI 引导
- ROCm 6.4.3/7.2.3/7.2.4 三通道可选
- 双 GPU all_reduce 探测与 RCCL 修复 overlay
- 180 秒稳定性基准与匿名遥测（opt-in）

## 适用场景

- 在 RX 7900 XTX 等消费级 AMD GPU 上搭建 PyTorch/LLM 环境
- 安装经 HIP/ROCm 隔离配置的 llama.cpp 运行时
- 排查多卡 ROCm/RCCL 集合通信故障
- 跟踪软件更新前后的 GPU 性能变化

## 场景标签

 · 领域:ML 基础设施/开发环境

## 证据(README 行号)

> L7: **Rusty Stack** is a comprehensive machine learning environment optimized for AMD GPUs. It provides a complete set o
> L9: Formerly known as "Stan's ML Stack", this project has been fully migrated to Rusty Stack — a native Rust CLI and TUI
> L211: cargo install rusty-stack --locked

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `6d4868db6b0b` · [字段定义](../../DATASET.md)*
