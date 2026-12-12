# ROCm/FastFlowLM

⭐ 2,144 · C++ · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/ROCm/FastFlowLM) · [官网](http://fastflowlm.com/) · 组织维护

**在 AMD Ryzen AI NPU 上本地运行 LLM 的运行时**

FastFlowLM（FLM）是一个面向 AMD Ryzen AI 芯片（XDNA2 NPU）的本地 LLM 推理运行时，同时支持 NPU 与 iGPU 执行。提供 CLI（flm run）与本地 Server 模式（REST 与 OpenAI 兼容 API），支持视觉、音频、嵌入模型与长上下文（最高 256k token），可从 Hugging Face 或 ModelScope 拉取模型。Windows 提供安装包，Linux 及源码构建文档齐备；NPU 后端引擎、内核与权重转换器已开源到 flm-dev-kit/。需较新 AMD NPU 驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单命令 CLI 与本地 Server 模式（端口 52625，REST/OpenAI API）
- 17 MB 轻量运行时，支持 NPU 与 iGPU 双后端
- NPU 引擎、内核与权重转换器开源在 flm-dev-kit/
- 256k 长上下文，模型可从 HuggingFace/ModelScope 下载

## 适用场景

- 在 Ryzen AI PC 上离线本地对话与视觉/音频推理
- 通过 OpenAI 兼容 API 接入本地应用
- 开发者从源码构建 NPU 引擎与内核

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: FastFlowLM runs LLMs with **Vision**, **Audio**, **Embedding**, and **MoE** support on AMD Ryzen™ AI, on both the *
> L106: - 🧰 Simple CLI and API (REST and OpenAI API)

## 星数曲线

```mermaid
xychart-beta
    title "ROCm/FastFlowLM 星数(近 22 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2033 --> 2154
    line [2043, 2048, 2053, 2055, 2056, 2064, 2072, 2075, 2079, 2086, 2091, 2094, 2100, 2102, 2107, 2112, 2114, 2115, 2116, 2121, 2142, 2144]
```

2026-11-13 2,043 → 2026-12-12 2,144（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b928bc068988` · [字段定义](../../DATASET.md)*
