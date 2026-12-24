# ROCm/FastFlowLM

⭐ 2,226 · C++ · 推送 2026-12-23 · [GitHub](https://github.com/ROCm/FastFlowLM) · [官网](http://fastflowlm.com/) · 组织维护 · 中文 README

**在 AMD Ryzen AI NPU/iGPU 上本地运行 LLM 的运行时**

FastFlowLM（FLM）是专为 AMD Ryzen AI（XDNA2 NPU）设计的本地 LLM 运行时，v1.0.13 起通过 HIP EP 后端同时支持 iGPU，覆盖 Vision、Audio、Embedding、MoE 模型，上下文最长 256k。提供 CLI（flm run/serve/pull）与本地 REST/OpenAI 兼容 API 服务器（默认端口 52625），模型经 HuggingFace 或 ModelScope 下载，全程本地离线运行。Windows 提供 .msi 安装包，Linux 需较新 glibc/libstdc++；NPU 后端引擎、内核与权重转换器已在 flm-dev-kit/ 开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 MB 运行时，一条命令运行模型，约 20 秒安装
- 同时支持 NPU 与 iGPU（HIP EP 后端），无需独立 GPU
- 提供 CLI 与 REST/OpenAI 兼容本地 API 两种模式
- NPU 后端设计开源：引擎、内核与权重转换器在 flm-dev-kit/

## 适用场景

- 在 Ryzen AI PC 上离线对话、语音与视觉推理
- 本地起 REST/OpenAI 兼容服务供应用接入
- 无独立 GPU 的笔记本上运行 20B 级本地模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: FastFlowLM runs LLMs with **Vision**, **Audio**, **Embedding**, and **MoE** support on AMD Ryzen™ AI, on both the *
> L18: - 💻 **Familiar to use.** One command to run a model, built for NPUs from the first line of code.
> L112: - 🧰 Simple CLI and API (REST and OpenAI API)

## 星数曲线

```mermaid
xychart-beta
    title "ROCm/FastFlowLM 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2072 --> 2240
    line [2086, 2091, 2094, 2100, 2102, 2107, 2112, 2114, 2115, 2116, 2121, 2142, 2144, 2150, 2154, 2156, 2159, 2161, 2167, 2173, 2181, 2194, 2211, 2218, 2226]
```

2026-11-25 2,086 → 2026-12-24 2,226（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bd679f3e7420` · [字段定义](../../DATASET.md)*
