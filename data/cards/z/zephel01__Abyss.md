# zephel01/Abyss

⭐ 100 · Cuda · MIT · 推送 2026-12-26 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**单消费级 GPU 运行 50-280 GB MoE 大模型的本地推理引擎**

面向单机场景的 MoE 模型推理引擎：将高频 expert 常驻 VRAM、次高频放入 pinned RAM、其余留在 NVMe SSD，按对话需求迁移，使超过显存容量的模型以可用速度运行。提供浏览器聊天界面与 OpenAI/Anthropic 兼容 API，支持 thinking 与工具调用。通过 setup 脚本一键选型下载 GGUF 并编译引擎，支持 Windows 与 Linux，AMD 经 HIP/ROCm 运行为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- expert 分层放置于 VRAM/RAM/NVMe 并按需迁移
- 提供 OpenAI 与 Anthropic 兼容 API 及浏览器聊天
- 按 GPU+RAM 尺寸提供预量化 GGUF，一条命令完成安装
- 支持 DGX Spark，AMD GPU 经 HIP 实验性运行

## 适用场景

- 在单张消费级 GPU 上本地运行超大 MoE 模型
- 本地起 OpenAI/Anthropic 兼容 API 供应用接入
- 按自身显卡与内存容量选择匹配的量化模型文件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L146: |Toolchain|CUDA 13.x (`nvcc`; 12.9 for a V100), g++, Python 3.10+; ROCm 10 on Linux, AMD's ROCm SDK 7.14 on Window

## 星数曲线

```mermaid
xychart-beta
    title "zephel01/Abyss 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 46 --> 101
    line [50, 54, 55, 56, 57, 58, 60, 61, 66, 72, 76, 79, 81, 82, 85, 88, 87, 88, 89, 90, 97, 97]
```

2026-11-27 50 → 2026-12-26 97（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a95d22fb0b7f` · [字段定义](../../DATASET.md)*
