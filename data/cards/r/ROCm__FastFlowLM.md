# ROCm/FastFlowLM

⭐ 2,211 · C++ · 推送 2026-12-21 · [GitHub](https://github.com/ROCm/FastFlowLM) · [官网](http://fastflowlm.com/) · 组织维护

**在 AMD Ryzen AI NPU/iGPU 上本地运行 LLM 的运行时**

FastFlowLM（FLM）是面向 AMD Ryzen AI 芯片的本地 LLM 运行时，支持在 NPU 与 iGPU 上运行带视觉、音频、嵌入与 MoE 能力的模型，提供 CLI 与本地服务器两种模式，服务器暴露 REST 与 OpenAI 兼容 API。Windows 提供 msi 安装包，17 MB 运行时；NPU 后端设计（引擎、内核、权重转换器）已开源在 flm-dev-kit/。要求 XDNA2 NPU 且 NPU 驱动版本不低于 32.0.203.311；模型默认从 HuggingFace 下载，也支持 ModelScope。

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

- 支持 NPU 与 iGPU 双路径（hip-ep），覆盖 Ryzen AI 全 SoC
- 单命令 CLI 与本地服务器（端口 52625，REST/OpenAI API）
- 长上下文最高 256k tokens，17 MB 运行时
- NPU 后端引擎、内核与权重转换器开源

## 适用场景

- 在 Ryzen AI 笔记本上离线运行本地大模型对话
- 为本地应用提供 OpenAI 兼容 API 的推理后端
- 无独立显卡环境下运行多模态（视觉/音频）模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: FastFlowLM runs LLMs with **Vision**, **Audio**, **Embedding**, and **MoE** support on AMD Ryzen™ AI, on both the *
> L108: - 🧰 Simple CLI and API (REST and OpenAI API)
> L19: - 📦 **Dedicated to Ryzen™ AI.** The only out-of-box runtime built exclusively for Ryzen™ AI, with both NPU and iGPU

## 星数曲线

```mermaid
xychart-beta
    title "ROCm/FastFlowLM 星数(近 24 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2066 --> 2224
    line [2079, 2086, 2091, 2094, 2100, 2102, 2107, 2112, 2114, 2115, 2116, 2121, 2142, 2144, 2150, 2154, 2156, 2159, 2161, 2167, 2173, 2181, 2194, 2211]
```

2026-11-23 2,079 → 2026-12-22 2,211（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4db1bd6bd797` · [字段定义](../../DATASET.md)*
