# ROCm/FastFlowLM

⭐ 2,159 · C++ · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/ROCm/FastFlowLM) · [官网](http://fastflowlm.com/) · 组织维护

**在 AMD Ryzen AI NPU/iGPU 上本地运行 LLM 的运行时**

FastFlowLM (FLM) 是面向 AMD Ryzen AI 芯片（XDNA2 NPU：Strix、Strix Halo、Kraken、Gorgon Point）的本地 LLM 运行时，支持 NPU 与 iGPU 两条执行路径，覆盖 Vision、Audio、Embedding 与 MoE 模型。提供 CLI（flm run/serve/pull）与本地 REST/OpenAI 兼容 API 服务器（默认端口 52625），模型从 Hugging Face 或 ModelScope 下载，支持最长 256k 上下文。Windows 提供 .msi 安装包，Linux 走源码构建；要求 NPU 驱动 32.0.203.311 及以上。许可为 MIT 开源编排代码加独立 NPU 二进制内核许可。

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

- 单命令 CLI 与 REST/OpenAI 兼容本地 API 服务器
- NPU 与 iGPU 双路径运行，覆盖 Vision/Audio/Embedding/MoE 模型
- 17 MB 轻量运行时，上下文窗口最长 256k tokens
- NPU 后端设计（引擎、内核、权重转换器）已开源在 flm-dev-kit/

## 适用场景

- 在 Ryzen AI PC 上离线本地对话运行 LLM/VLM
- 为本地应用提供 OpenAI 兼容的推理 API 端点
- 通过 ModelScope 在 HuggingFace 不可达地区下载模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: FastFlowLM runs LLMs with **Vision**, **Audio**, **Embedding**, and **MoE** support on AMD Ryzen™ AI, on both the *
> L19: - 📦 **Dedicated to Ryzen™ AI.** The only out-of-box runtime built exclusively for Ryzen™ AI, with both NPU and iGPU
> L108: - 🧰 Simple CLI and API (REST and OpenAI API)

## 星数曲线

```mermaid
xychart-beta
    title "ROCm/FastFlowLM 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2043 --> 2169
    line [2053, 2055, 2056, 2064, 2072, 2075, 2079, 2086, 2091, 2094, 2100, 2102, 2107, 2112, 2114, 2115, 2116, 2121, 2142, 2144, 2150, 2154, 2156, 2159]
```

2026-11-17 2,053 → 2026-12-16 2,159（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3e8c8f148d69` · [字段定义](../../DATASET.md)*
