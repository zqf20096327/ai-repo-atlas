# AttilaKirby95/lustify-workflows-cuda

⭐ 54 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/AttilaKirby95/lustify-workflows-cuda) · [官网](https://wiredevelop.pt/x64-hub.php?node=lustify-workflows-cuda) · 个人维护

**面向 Windows 用户的预配置 ComfyUI 式本地图像工作流便携包**

一个面向 Windows 10/11 (x64) 的自包含发行包：捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，启动后提供浏览器界面（127.0.0.1:7860）与 OpenAI 兼容 API 端点，无需全局 Python 环境或手动编译 C++ wheel。包含便携式模型/LoRA/工作流 JSON 目录结构，面向 8GB–24GB 显存的 NVIDIA RTX GPU 做低显存量化卸载。安装方式为发布页在线 setup 命令或离线 zip 解压。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的自包含 Windows x64 环境
- GGUF 与 FP8 量化，针对 8GB/12GB/16GB/24GB RTX 显存做内存卸载
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式 checkpoints/LoRA/工作流 JSON 单目录组织

## 适用场景

- 在 Windows 本地直接运行预配置的生成工作流
- 低显存 RTX 显卡上以 GGUF/FP8 量化方式运行模型
- 通过本地 OpenAI 兼容 API 端点对接其他工具

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Lustify Workflows** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 1
> L20: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
> L21: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "AttilaKirby95/lustify-workflows-cuda 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 42 --> 194
    line [182, 175, 54]
```

2026-12-02 182 → 2026-12-04 54（-128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `623dbad644d0` · [字段定义](../../DATASET.md)*
