# mikecovlee/qwen3.8-27b-24gb-recipe

⭐ 13 · PowerShell · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mikecovlee/qwen3.8-27b-24gb-recipe) · 个人维护 · 中文 README

**在 24GB NVIDIA GPU 上本地运行 Qwen3.8-27B 的 llama.cpp 部署配方**

提供两套在单张 24GB NVIDIA GPU 上用 llama.cpp（b12302, CUDA 13.5）本地运行 Qwen3.8-27B 的配方：IQ3_S-mtp（带视觉）与 UD-Q4_K_XL（更高量化精度），每套附安装、启动、验证与基准脚本。支持 256K 原生上下文（q4_0 KV 量化）、MTP 投机解码、OpenAI 兼容 API（端口 8080、无 API key），并给出 RTX A5000 上的预填充/解码速度与 TTFT 基准数据及常见故障排查。要求 Windows 10/11、32GB 以上内存，两套配方共享端口与 GPU，同一时间只能运行一套。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两套按显存预算与视觉需求选择的量化配方（IQ3_S-mtp / UD-Q4_K_XL）
- 256K 原生上下文，无需 rope scaling，q4_0 KV 量化
- MTP 投机解码与可选 GPU 视觉编码器（mmproj，OpenAI image_url 格式）
- 一键可断点续传、带大小校验的 PowerShell 安装脚本

## 适用场景

- 在自己的 RTX 3090/4090/A5000 上本地部署 27B 模型
- 为 opencode 等编辑器接入本地 OpenAI 兼容 API
- 复现长上下文（256K）下的推理基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # Qwen3.8-27B on a 24 GB GPU with llama.cpp
> L3: A ready-to-run setup for serving **Qwen3.8-27B** locally on a single **24 GB NVIDIA GPU** with llama.cpp. Two recipe
> L34: |GPU|24 GB NVIDIA (tested: RTX A5000, driver 597.16; 3090/4090 compatible)|

## 星数曲线

```mermaid
xychart-beta
    title "mikecovlee/qwen3.8-27b-24gb-recipe 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cc1a834e3203` · [字段定义](../../DATASET.md)*
