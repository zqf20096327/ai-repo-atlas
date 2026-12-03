# lintel195/flux-local-ai

⭐ 213 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/lintel195/flux-local-ai) · 个人维护

**面向 Windows 用户的 Flux 本地 AI 图像生成便携整合包**

一个预配置的自包含 Windows 10/11 x64 分发包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，面向想在本地 NVIDIA RTX 显卡（8-24GB VRAM）上运行 Flux 的用户。提供一键启动的本地 WebUI（127.0.0.1:7860）和 OpenAI 兼容 API 端点，便携式目录集中管理 checkpoints、LoRA 与 workflow JSON。通过 Release 页面提供 Package Bootstrapper 一行命令或离线 .zip 归档两种安装方式，声称无需全局 Python 环境或手动 C++ wheel 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GGUF 与 FP8 低显存量化，面向 8-24GB VRAM 的 NVIDIA RTX GPU
- 捆绑 CUDA 12.8、Triton 与 FlashAttention-2 / SageAttention 加速内核
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式目录统一管理 checkpoints、LoRA 与 workflow JSON

## 适用场景

- 在 Windows 本地 RTX 显卡上离线运行 Flux 图像生成
- 通过 OpenAI 兼容 API 端点对接本地生成服务
- 低显存（8GB）环境下运行量化模型
- 便携目录管理模型、LoRA 与工作流文件

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L11: **Flux** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, 
> L15: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `22e46a5e0fdc` · [字段定义](../../DATASET.md)*
