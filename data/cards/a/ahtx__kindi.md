# ahtx/kindi

⭐ 213 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/ahtx/kindi) · [官网](https://amirhusain.com/software/kindi/) · 个人维护

**低成本 GPU/CPU 上的本地 LLM 推理引擎，提供 OpenAI 兼容 API**

Kindi 是面向低成本硬件的语言模型推理引擎：支持 NVIDIA Kepler 到 RTX 50 系列、AMD Radeon 780M/840M/8060S 及 x86-64 AVX2 CPU，运行 Bonsai、Nemotron Lightning、DeepSeek-V4.1-Flash 等模型。服务器提供 OpenAI 兼容 API、prompt cache、工具调用、思考模式与投机解码，并通过 MTP/DSpine/DSpark 起草头加速。安装走一键脚本或 Docker 镜像（CUDA/ROCm），README 另附逐卡实测基准。许可为 AGPL-3.0，另有商业许可。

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

- 支持从 1 GB Quadro K420 到 RTX 50 系列与 AMD RDNA2/3/3.5 显卡及 x86-64 CPU
- OpenAI 兼容服务器，含 prompt cache、工具调用、思考模式与投机解码
- MTP 头起草使 greedy 输出与 llama.cpp 逐 token 一致
- 提供一键安装脚本（Linux/Windows）与 ghcr.io 预构建 CUDA/ROCm 镜像

## 适用场景

- 用 1-8 GB 的旧显卡或核显在本地跑大模型
- 在没有 GPU 的 x86-64 服务器上用 CPU 推理
- 为本地模型接 OpenAI 兼容客户端（Open WebUI、LM Studio、Jan）
- 在单张 12 GB 卡加内存上运行 DeepSeek-V4.1-Flash

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Kindi is a custom inference engine for language models on low-cost GPUs. It runs Prism ML's ternary
> L13: supports AMD Radeon 780M, 840M and 8060S graphics, and x86-64 CPUs. The OpenAI-compatible server has a prompt
> L177: |Software|Docker with the NVIDIA Container Toolkit (or the installer's device passthrough) - **or** CUDA 10.2 + Py

## 星数曲线

```mermaid
xychart-beta
    title "ahtx/kindi 星数(近 26 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 23 --> 230
    line [74, 85, 100, 107, 111, 40, 146, 152, 154, 157, 158, 159, 173, 184, 190, 191, 196, 197, 199, 203, 208, 210, 212, 211, 213, 213]
```

2026-10-29 74 → 2026-12-01 213（+139）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `9e6e98177f79` · [字段定义](../../DATASET.md)*
