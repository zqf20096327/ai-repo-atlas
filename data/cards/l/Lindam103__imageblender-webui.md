# Lindam103/imageblender-webui

⭐ 198 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Lindam103/imageblender-webui) · 个人维护 · 中文 README

**给 Windows 用户的本地图像生成便携整合包，免配置开箱即用**

ImageBlender 是面向 Windows 10/11 x64 的预配置自包含发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，启动时无需配置全局 Python 环境或手动编译 C++ wheel。提供一键启动的本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，内置按 VRAM 分档（8/12/16/24GB）的显存卸载策略，以及集中存放 checkpoints、LoRA 与 workflow JSON 的便携目录。安装方式为 Release 页面的安装命令或下载 .zip 解压；依赖捆绑的 Visual C++ Redistributable。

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

- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时
- 针对 8/12/16/24GB NVIDIA RTX GPU 的低显存量化卸载
- checkpoints、LoRA、workflow JSON 集中于便携目录

## 适用场景

- 在 Windows 本地不搭环境直接运行图像生成工作流
- 低显存显卡上通过 GGUF/FP8 量化运行模型
- 通过 OpenAI 兼容 API 端点接入本地生成服务

## 场景标签

`图像生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **ImageBlender** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, 
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L20: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## 星数曲线

```mermaid
xychart-beta
    title "Lindam103/imageblender-webui 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 197 --> 206
    line [205, 198]
```

2026-12-02 205 → 2026-12-03 198（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `1b2b0cd6394b` · [字段定义](../../DATASET.md)*
