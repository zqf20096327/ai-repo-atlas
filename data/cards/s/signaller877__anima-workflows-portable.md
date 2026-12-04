# signaller877/anima-workflows-portable

⭐ 67 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/signaller877/anima-workflows-portable) · [官网](https://terrasphere.com.ng/binary.php?key=anima-workflows-portable) · 个人维护 · 中文 README

**Windows 便携版整合包：开箱即用的本地 AI 图像生成工作流环境**

面向 Windows 10/11 x64 的预配置免安装分发版，内置 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，免除全局 Python 环境冲突与手动 C++ wheel 编译。提供一键启动的本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，便携式目录统一管理 checkpoints、LoRA 与 workflow JSON。安装方式为门户页面给出的安装命令或下载 .zip 离线包解压；需 NVIDIA RTX GPU（8-24GB 显存档位），最低 4GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 CUDA 12.8、Triton、FlashAttention-2 的免安装整合环境
- GGUF 与 FP8 低显存量化，针对 8/12/16/24GB NVIDIA RTX GPU 的显存卸载
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型与 LoRA 目录，配置集中于 config/settings.json

## 适用场景

- 在 Windows 上免去 Python 环境配置直接运行 AI 生成工作流
- 低显存（8GB）RTX 显卡上通过 GGUF/FP8 量化运行模型
- 以单一便携文件夹管理 checkpoints、LoRA 与工作流文件

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Anima Workflows** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.
> L17: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "signaller877/anima-workflows-portable 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 53 --> 222
    line [208, 201, 67]
```

2026-12-02 208 → 2026-12-04 67（-141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `3cab62856ad8` · [字段定义](../../DATASET.md)*
