# snipe6941/deepbump-fp8-x64

⭐ 186 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/snipe6941/deepbump-fp8-x64) · 个人维护 · 中文 README

**面向 Windows 用户的本地 AI WebUI 便携整合包（FP8/CUDA）**

Deepbump 是一个自包含的 Windows 10/11 x64 预配置发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，解压后可直接启动，避免全局 Python 环境冲突和手动编译 C++ wheel。提供一键启动的浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型、LoRA 与工作流 JSON 存放于单一便携目录，针对 8–24GB 显存的 NVIDIA RTX GPU 提供低显存量化方案。安装方式为发布页的一行引导命令或离线 zip 归档。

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

- 预捆绑 CUDA 12.8、Triton、FlashAttention-2 运行时，开箱即用
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF 与 FP8 低显存量化，适配 8/12/16/24GB NVIDIA RTX 显卡
- 便携式模型、LoRA 与工作流目录结构

## 适用场景

- 在 Windows 上免配置运行本地 AI 生成环境
- 低显存 RTX 显卡上用 GGUF/FP8 量化运行模型
- 通过 OpenAI 兼容 API 在本地调用模型

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L11: **Deepbump** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Trit
> L16: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L19: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `fe5031cfc4f1` · [字段定义](../../DATASET.md)*
