# cooperpetrel/comfyui-desktop-cuda

⭐ 234 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/cooperpetrel/comfyui-desktop-cuda) · 个人维护 · 中文 README

**预配置 Windows CUDA 版 ComfyUI 便携分发，开箱运行本地图像生成**

面向 Windows 10/11 x64 用户的 ComfyUI Desktop 预配置便携发行版（v2.9.5），捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译即可直接启动。功能包括低显存显存卸载（针对 8-24GB RTX 显卡）、便携式模型与 LoRA 目录、本地 WebUI 与 OpenAI 兼容 API 端点（127.0.0.1:7860）。安装通过 Release 页面的 setup 命令或下载 .zip 压缩包解压完成，配置位于 config/settings.json。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 运行时，免编译直接启动
- GGUF/FP8 低显存量化，适配 8/12/16/24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式 checkpoints/LoRA/workflow 目录组织

## 适用场景

- 在 Windows 上免配置 Python 环境直接运行 ComfyUI 生图工作流
- 低显存显卡上通过 GGUF/FP8 量化运行模型
- 本地部署带 OpenAI 兼容 API 的图像生成服务

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **ComfyUI Desktop** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.
> L17: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "cooperpetrel/comfyui-desktop-cuda 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 233 --> 244
    line [243, 234]
```

2026-12-02 243 → 2026-12-03 234（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `22e5445f918f` · [字段定义](../../DATASET.md)*
