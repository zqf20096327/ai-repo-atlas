# ShinMegamiBoson/lookatmyquant

⭐ 780 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ShinMegamiBoson/lookatmyquant) · [官网](https://lookatmyquant.com) · 个人维护

**LLM 量化编译器，提供 Apple Silicon/CUDA/iOS 本地运行时**

LookAtMyQuant 是一个量化编译器与多平台运行时：按 KL 散度衡量逐块压缩对输出的损伤，在给定体积预算内为各存储块选择编码，将模型压入目标内存。针对 Apple Silicon（MLX）、NVIDIA GPU（CUDA）与 iOS/macOS（Swift）提供运行时，并发布多个已量化模型（Inkling-2-Mini、Qwen 系列等）与本地监控模型 Sentinel。快速启动为 pip 安装，提供 `lamq` 命令行。性能数据均在 README 中给出测试条件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 KL 散度逐块分配码率的量化编译器
- MLX/Metal、CUDA、Swift 三类运行时
- 支持无损投机解码（Turbo4/EAGLE-2 自适应树）
- 本地 Sentinel 欺骗/后门监控模型（0.39–4.5 GB）

## 适用场景

- 把大模型压缩到手机/笔记本内存预算内本地运行
- 在 Apple Silicon 上跑带投机解码的 4-bit 模型
- 本地部署模型输出的欺骗与后门监控器
- 为 GPU 推理准备低比特打包模型文件

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: LookAtMyQuant is a quantization compiler and multi-platform runtime for Apple Silicon (MLX), NVIDIA GPUs (CUDA), and
> L85: pip install git+https://github.com/ShinMegamiBoson/lookatmyquant.git


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `092b95bc6dc4` · [字段定义](../../DATASET.md)*
