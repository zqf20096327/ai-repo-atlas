# ahtx/kindi

⭐ 254 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/ahtx/kindi) · [官网](https://amirhusain.com/software/kindi/) · 个人维护

**面向低成本 GPU/Arm/CPU 的本地 LLM 推理引擎**

Kindi 是一个自研的语言模型推理引擎，定位为在低成本显卡上运行本地 LLM：支持 NVIDIA Kepler 到 RTX 50 系列、AMD Radeon 部分型号、Intel Arc、x86-64 CPU，并提供 OpenAI 兼容服务器（含 prompt cache、tool calls、thinking mode、推测解码）。模型保留在磁盘/内存的专家卸载机制可让 35B 级 MoE 模型在 8–12 GB 显存卡上运行。以 AGPL-3.0 许可发布，另提供商业许可；README 以大量同卡同文件对照 llama.cpp 的实测数据为主要内容。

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

- OpenAI 兼容服务器，支持 prompt cache、tool calls、thinking mode 与推测解码
- 支持 NVIDIA Kepler（1 GB Quadro K420）至 RTX 50、AMD Radeon 780M/840M/8060S 与 x86-64 CPU
- 专家保留在 RAM/磁盘的卸载机制，使 MoE 模型可在小显存卡运行
- exact head 路径下输出与 llama.cpp 逐 token 一致

## 适用场景

- 在 8–12 GB 显存的旧显卡上运行 35B 级 MoE 模型
- 为本地部署提供 OpenAI 兼容的推理 API 服务
- 在无独立显卡的 CPU 上运行量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: Kindi is a custom inference engine for language models on low-cost GPUs. It runs Prism ML's ternary
> L21: supports AMD Radeon 780M, 840M and 8060S graphics, and x86-64 CPUs. The OpenAI-compatible server has a prompt

## 星数曲线

```mermaid
xychart-beta
    title "ahtx/kindi 星数(近 23 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 192 --> 259
    line [197, 199, 203, 208, 210, 212, 211, 213, 216, 218, 228, 230, 232, 235, 241, 243, 247, 248, 251, 252, 253, 254, 254]
```

2026-11-22 197 → 2026-12-21 254（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `4c986e3f46cf` · [字段定义](../../DATASET.md)*
