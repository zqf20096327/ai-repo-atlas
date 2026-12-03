# harvestdell/comfyui-image-workflows-local-ai

⭐ 179 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/harvestdell/comfyui-image-workflows-local-ai) · 个人维护 · 中文 README

**Windows 免安装版 ComfyUI 图像工作流整合包：本地生成图像**

面向 Windows 10/11 x64 的预配置 ComfyUI 整合发行包，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，无需配置全局 Python 环境或手动编译 C++ wheel 即可启动。提供浏览器端 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，以便携目录组织 checkpoint、LoRA 与工作流 JSON。安装方式为门户页面提供的 setup 命令或下载 .zip 离线包解压运行。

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

- 预配置便携发行包，内置 CUDA 12.8 / Triton / FlashAttention-2
- GGUF 与 FP8 低显存量化，面向 8GB–24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携目录统一管理 checkpoint、LoRA 与工作流 JSON

## 适用场景

- Windows 本地运行 ComfyUI 图像生成工作流
- 低显存 NVIDIA 显卡上加载量化模型生成图像
- 不配置 Python 环境直接开箱运行生图工具

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **ComfyUI Image Workflows** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with 
> L17: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "harvestdell/comfyui-image-workflows-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 178 --> 185
    line [184, 179]
```

2026-12-02 184 → 2026-12-03 179（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `7a7bf4772d00` · [字段定义](../../DATASET.md)*
