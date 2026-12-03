# relay58/taesdxl-encoder-fp8

⭐ 160 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/relay58/taesdxl-encoder-fp8) · 个人维护 · 中文 README

**Windows 便携版 TAESDXL Encoder 运行环境整合包，开箱即用**

面向 Windows 10/11 x64 的预配置自包含发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，声称无需配置全局 Python 环境或手动编译 C++ wheel。提供本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点启动，内置便携式模型与 LoRA 目录。要求 NVIDIA RTX GPU，面向 8–24GB 显存场景做低显存量化与内存卸载。安装方式为门户页面给出的 setup 命令或下载 .zip 离线包解压。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 面向 8GB–24GB NVIDIA RTX 显存的低显存量化与内存卸载
- 便携式 checkpoints/LoRA/工作流 JSON 目录结构

## 适用场景

- 在 Windows 上免配置 Python 环境直接运行 TAESDXL Encoder
- 低显存 RTX 显卡上以 GGUF/FP8 量化运行
- 通过本地 OpenAI 兼容 API 端点接入流程

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **TAESDXL Encoder** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L21: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## 星数曲线

```mermaid
xychart-beta
    title "relay58/taesdxl-encoder-fp8 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 159 --> 164
    line [163, 160]
```

2026-12-02 163 → 2026-12-03 160（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `92a883363f06` · [字段定义](../../DATASET.md)*
