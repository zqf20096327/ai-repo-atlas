# ahtx/kindi

⭐ 254 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/ahtx/kindi) · [官网](https://amirhusain.com/software/kindi/) · 个人维护

**在低成本 GPU 与 CPU 上运行本地 LLM 的推理引擎**

Kindi 是一个自研语言模型推理引擎，面向低成本硬件：支持 NVIDIA Kepler 至 RTX 50 系列显卡、AMD Radeon 780M/840M/8060S、Intel Arc、x86-64 CPU 与 Apple silicon。运行 Bonsai 三值模型、DeepSeek-V4.1-Flash、Qwen3.6/3.8、Nemotron Lightning 等模型，提供 OpenAI 兼容服务器，含 prompt 缓存、工具调用、思考模式、投机解码与 MTP head。通过 curl/PowerShell 脚本安装，Windows 走 WSL2。许可证为 AGPL-3.0，另提供商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 1 GB 显存的 Quadro K420 至 RTX 50 系列、Radeon 780M/8060S 与无 AVX 的 CPU
- OpenAI 兼容服务器：prompt 缓存、工具调用、thinking mode、投机解码、Responses API
- 精确路径下输出与 llama.cpp 同一模型文件逐 token 一致（kindi verify 校验）
- 含 LoRA 适配器、结构化输出、chat 会话保存等实验性能力

## 适用场景

- 在老旧或低显存显卡上本地运行大模型推理
- 在没有 GPU 的 x86 服务器上跑 MoE 模型
- 需要 OpenAI 兼容接口的本地推理服务
- 在 AMD Radeon 核显/独显上运行三值 Bonsai 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: Kindi is a custom inference engine for language models on low-cost GPUs. It runs Prism ML's ternary
> L19: supports AMD Radeon 780M, 840M and 8060S graphics, and x86-64 CPUs. The OpenAI-compatible server has a prompt
> L179: Linux x86-64:

## 星数曲线

```mermaid
xychart-beta
    title "ahtx/kindi 星数(近 24 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 191 --> 259
    line [196, 197, 199, 203, 208, 210, 212, 211, 213, 216, 218, 228, 230, 232, 235, 241, 243, 247, 248, 251, 252, 253, 254, 254]
```

2026-11-21 196 → 2026-12-20 254（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `74c94ac6b6d0` · [字段定义](../../DATASET.md)*
