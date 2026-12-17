# ahtx/kindi

⭐ 254 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/ahtx/kindi) · [官网](https://amirhusain.com/software/kindi/) · 个人维护

**低配 GPU 与 CPU 上的本地 LLM 推理引擎，提供 OpenAI 兼容服务**

Kindi 是一个自研的语言模型推理引擎，面向低价显卡（1 GB Quadro K420 到 RTX 50 系列）、AMD Radeon 与 x86-64/Apple CPU。内置 OpenAI 兼容服务器，提供提示缓存、工具调用、思考模式、投机解码与 MTP 头草拟，输出与 llama.cpp 逐 token 一致（exact head 路径）。以 shell 脚本安装，自动检测显卡、下载模型并启动 127.0.0.1:8093 服务；README 以大量同卡同文件对比基准作为主要内容。AGPL-3.0 许可，另有商业许可。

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

- OpenAI 兼容服务器：提示缓存、工具调用、思考模式、投机解码
- 支持 NVIDIA Kepler 至 Blackwell、AMD Radeon 780M/840M/8060S、无 AVX 的 x86-64 CPU 与 Apple silicon
- MTP 头草拟默认开启，贪心输出与 plain 解码逐 token 一致
- kindi verify 对照 Prism 运行时参考校验模型

## 适用场景

- 在旧款或低价 NVIDIA 卡上本地运行大语言模型
- 在没有独显的 CPU 上运行小型与 MoE 模型
- 通过 OpenAI 兼容 API 在本地接入现有应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Kindi is a custom inference engine for language models on low-cost GPUs. It runs Prism ML's ternary
> L16: supports AMD Radeon 780M, 840M and 8060S graphics, and x86-64 CPUs. The OpenAI-compatible server has a prompt
> L18: the output of llama.cpp for the same model file, token for token. Version 0.7.0 adds Qwen3.8-Flash-Next, a 125B mix

## 星数曲线

```mermaid
xychart-beta
    title "ahtx/kindi 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 184 --> 259
    line [190, 191, 196, 197, 199, 203, 208, 210, 212, 211, 213, 216, 218, 228, 230, 232, 235, 241, 243, 247, 248, 251, 252, 253]
```

2026-11-18 190 → 2026-12-17 253（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `dfc9a602390b` · [字段定义](../../DATASET.md)*
