# ProteusFR/Basalt-Studio

⭐ 13 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ProteusFR/Basalt-Studio) · 个人维护

**Windows 桌面 GUI：让 RTX 50 系用户免命令行本地运行 LLM**

面向 Windows x64 与 NVIDIA Blackwell GPU（计算能力 12.0）用户的桌面应用，封装 Basalt 推理引擎：提供模型目录下载与导入、本地聊天、上下文与内存配置、tokens/s 生成速度与 GPU 使用监控、闲置卸载、基准测试，并内置仅监听 127.0.0.1 的本地服务器，暴露 OpenAI 与 Anthropic 兼容 API，可让 Claude Code 等工具连接本地模型、多模型按需加载。安装器/便携 ZIP 分发，引擎、CUDA cuBLAS 与 Python 环境由应用内自动安装。RTX 30/40 系、AMD、Intel 与纯 CPU 系统不可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 OpenAI 与 Anthropic 兼容本地 API，可接入 Claude Code 等工具
- Check fit 功能预估模型的 RAM/VRAM 占用并保存每包配置档案
- 应用内自动安装 Basalt 引擎、CUDA 13 cuBLAS 与 uv/Python 3.13，无需单独装开发工具
- 支持多模型单地址按需加载与闲置自动卸载

## 适用场景

- 在自己的 RTX 50 系电脑上下载并本地聊天运行 LLM
- 为 Claude Code 等工具提供本地 OpenAI/Anthropic 兼容 API
- 加载前预估模型显存/内存占用，避免加载失败
- 通过一个地址向多个本地模型提供 API 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Basalt Studio** is a Windows desktop app for running large language models on your own PC. You can install the eng
> L35: Basalt is the inference engine that runs the models and generates replies. Studio uses Basalt 0.10.0, optimized for
> L39: The built-in server offers OpenAI- and Anthropic-compatible APIs. You can connect tools such as Claude Code to a lo

## 星数曲线

```mermaid
xychart-beta
    title "ProteusFR/Basalt-Studio 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 14
    line [10, 11, 13, 13]
```

2026-12-21 10 → 2026-12-31 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `7aaff7c5b717` · [字段定义](../../DATASET.md)*
