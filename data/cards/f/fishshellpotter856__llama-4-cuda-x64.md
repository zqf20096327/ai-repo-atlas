# fishshellpotter856/llama-4-cuda-x64

⭐ 144 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/fishshellpotter856/llama-4-cuda-x64) · 个人维护

**Windows x64 便携版 Llama 4 本地运行包：下载即运行**

面向 Windows 10/11 x64 的 Llama 4 预配置便携发行包，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声明无需全局 Python 环境或手动编译 C++ wheel。启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，便携目录统一管理 checkpoint、LoRA 与工作流 JSON。安装方式为从 Release 页面获取 setup 命令或下载 .zip 解压；配置经 config/settings.json 调整。声明针对 8–24GB 显存的 NVIDIA RTX GPU 做低显存量化卸载。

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

- 内置 CUDA 12.8、Triton、FlashAttention-2、SageAttention 的免安装便携环境
- GGUF 与 FP8 低显存量化，声明适配 8/12/16/24GB NVIDIA RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携目录集中管理模型、LoRA 与工作流 JSON

## 适用场景

- Windows 上免配置本地运行 Llama 4 生成文本
- 通过 OpenAI 兼容 API 在本地接入模型
- 低显存 RTX 显卡上以量化方式加载模型

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **Llama 4** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Trito
> L17: - **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Llama 4** with zero dependency con
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "fishshellpotter856/llama-4-cuda-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 143 --> 151
    line [150, 144]
```

2026-12-02 150 → 2026-12-03 144（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `92fdf8b07cb0` · [字段定义](../../DATASET.md)*
