# ahtx/kindi

⭐ 211 · Python · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/ahtx/kindi) · [官网](https://amirhusain.com/software/kindi/) · 个人维护

**在低价 GPU 与 CPU 上运行本地 LLM 的推理引擎**

Kindi 是一个面向语言模型的自研推理引擎，支持 NVIDIA Kepler 至 RTX 50 系列显卡、AMD Radeon 780M/840M/8060S 以及 x86-64 CPU。提供 OpenAI 兼容 API 服务器，内置 prompt 缓存、工具调用、思考模式与投机解码。支持 Ternary Bonsai 系列、AH-Nanbeige4.3-33B、Nemotron 3.5 Lightning、DeepSeek-V4.1-Flash、Qwen3.8-Flash-Next 等模型。Linux 通过 curl 安装脚本部署，Windows 经 WSL2 安装，也可用 Docker 镜像运行；许可为 AGPL-3.0，另有商业许可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 服务器，含 prompt 缓存、工具调用、思考模式与投机解码
- 支持从 1 GB 显存的 Quadro K420 到 RTX 50 系列及 AMD Radeon 显卡与 x86-64 CPU
- 提供 Linux/Windows 一键安装脚本与 ghcr.io 容器镜像（CUDA 与 ROCm 版）
- 支持 MTP 投机解码与 DSpine/DSpark drafter

## 适用场景

- 在低价或老旧 NVIDIA/AMD 显卡上本地运行大语言模型
- 通过 OpenAI 兼容 API 接入 Open WebUI、LM Studio、Jan 等聊天客户端
- 仅用 CPU（x86-64 AVX2）运行 Bonsai 系列模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Kindi is a custom inference engine for language models on low-cost GPUs. It runs Prism ML's ternary
> L13: supports AMD Radeon 780M, 840M and 8060S graphics, and x86-64 CPUs. The OpenAI-compatible server has a prompt
> L110: ### Install

## 星数曲线

```mermaid
xychart-beta
    title "ahtx/kindi 星数(近 26 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 23 --> 229
    line [68, 72, 74, 85, 100, 107, 111, 40, 146, 152, 154, 157, 158, 159, 173, 184, 190, 191, 196, 197, 199, 203, 208, 210, 212, 211]
```

2026-10-27 68 → 2026-11-29 211（+143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `adc77f30a3e0` · [字段定义](../../DATASET.md)*
