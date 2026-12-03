# sMccullough30/stability-matrix-local-ai

⭐ 187 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/sMccullough30/stability-matrix-local-ai) · 个人维护 · 中文 README

**Windows x64 本地 AI 图像生成便携整合包，免配置直接运行**

README 描述的 Stability Matrix v3.5.8 是面向 Windows 10/11 x64 的自包含便携分发，内含 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声称无需全局 Python 环境或手动编译即可启动。提供本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，用便携目录管理 checkpoints、LoRA 与工作流 JSON，针对 8–24GB 显存的 NVIDIA RTX GPU 做低显存量化卸载。安装方式为 release 页的一条命令引导器或离线 .zip 归档，参数经 data/preferences.json 调整。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内含 CUDA 12.8、Triton、FlashAttention-2 的免编译便携环境
- GGUF 与 FP8 低显存量化，覆盖 8/12/16/24GB 显存
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携目录统一管理模型、LoRA 与工作流 JSON

## 适用场景

- 在 Windows 本地免配置运行图像生成工作室
- 用一条命令或离线包在多台机器间便携部署
- 在低显存 RTX 显卡上以量化方式运行模型

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: **Stability Matrix** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12
> L16: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L27: |**Platform**|Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64|


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `f5fe1880ada6` · [字段定义](../../DATASET.md)*
