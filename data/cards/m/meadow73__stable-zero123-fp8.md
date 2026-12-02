# meadow73/stable-zero123-fp8

⭐ 207 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/meadow73/stable-zero123-fp8) · 个人维护

**面向 Windows 用户的 Stable Zero123 本地推理便携运行包**

将 Stable Zero123 打包为 Windows 10/11 x64 自包含发行版，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译即可启动。提供一键启动的本地浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型与 LoRA 以便携目录组织。安装通过发布门户的 setup 命令或离线 .zip 解压完成。最低内存 4 GB，针对 8–24 GB 显存的 NVIDIA RTX GPU 做显存卸载优化。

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

- 内置 CUDA 12.8/Triton/GGUF/FP8 运行时的自包含 Windows 发行版
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 低显存量化，覆盖 8–24 GB RTX 显卡
- 便携式模型、LoRA 与 workflow JSON 目录

## 适用场景

- 在 Windows 上离线运行 Stable Zero123 生成 3D 视图图像
- 低显存显卡上通过 GGUF/FP8 量化运行模型
- 需要本地 OpenAI 兼容 API 端点接入工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Stable Zero123** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8
> L17: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `b8ea9f03ae4e` · [字段定义](../../DATASET.md)*
