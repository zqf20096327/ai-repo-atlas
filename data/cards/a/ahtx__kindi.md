# ahtx/kindi

⭐ 254 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/ahtx/kindi) · [官网](https://amirhusain.com/software/kindi/) · 个人维护

**在低价 GPU 与 CPU 上运行本地 LLM 的推理引擎**

Kindi 是一个面向低价硬件的语言模型推理引擎，支持从 1 GB 显存的 Kepler 卡到 RTX 50 系列、CMP 170HX、AMD Radeon 780M/840M/8060S、x86-64 CPU 与 Apple silicon，运行 Ternary Bonsai 系列、DeepSeek-V4.1-Flash、Qwen/Ornith/Nemotron 等 GGUF 模型。提供 OpenAI 兼容服务器，含 prompt cache、tool calls、thinking mode、MTP 投机解码与多请求并发。通过安装脚本部署，安装器自动检测显卡、下载模型并校验 sha256。以 AGPL-3.0 许可发布，另有商业许可。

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

- 支持 NVIDIA Kepler 至 Blackwell、AMD Radeon、Intel Arc、x86-64 CPU 与 Apple silicon
- OpenAI 兼容服务器含 prompt cache、tool calls、thinking mode 与投机解码
- 精确路径下 greedy 输出与 llama.cpp 对同一模型文件逐 token 一致
- 安装脚本自动检测显卡、下载并校验模型、启动 127.0.0.1:8093 服务

## 适用场景

- 在一 GB 级显存的旧 Quadro 卡上运行本地 LLM
- 在 AMD Radeon 或纯 CPU 环境部署 OpenAI 兼容推理服务
- 在同一硬件上对比不同推理引擎的实测速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Kindi is a custom inference engine for language models on low-cost GPUs. It runs Prism ML's ternary
> L16: supports AMD Radeon 780M, 840M and 8060S graphics, and x86-64 CPUs. The OpenAI-compatible server has a prompt
> L135: Run `kindi use bonsai25-27b` to download and select Prism ML's Bonsai 2.5 27B PTQ1_0 text

## 星数曲线

```mermaid
xychart-beta
    title "ahtx/kindi 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 191 --> 259
    line [196, 197, 199, 203, 208, 210, 212, 211, 213, 216, 218, 228, 230, 232, 235, 241, 243, 247, 248, 251, 252, 253, 254, 254]
```

2026-11-20 196 → 2026-12-19 254（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b6e1f9928380` · [字段定义](../../DATASET.md)*
