# ROCm/FastFlowLM

⭐ 2,142 · C++ · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/ROCm/FastFlowLM) · [官网](http://fastflowlm.com/) · 组织维护 · 中文 README

**在 AMD Ryzen AI NPU/iGPU 上本地运行 LLM 的运行时**

FastFlowLM（FLM）是一个面向 AMD Ryzen™ AI 平台的本地 LLM 推理运行时，支持 NPU 与 iGPU 执行，涵盖文本、视觉（VLM）、音频、Embedding 与 MoE 模型，上下文窗口最高 256k。提供 CLI（flm run/pull/serve/list）与本地 Server 模式（默认端口 52625），对外暴露 REST 与 OpenAI 兼容 API；模型从 HuggingFace 或 ModelScope 下载，需 NPU 驱动 32.0.203.311 以上。Windows 提供 msi 安装包，Linux 与源码构建见文档。NPU 后端（引擎、内核、权重转换器）已开源在 flm-dev-kit/。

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

- CLI 一条命令运行模型，本地 Server 暴露 REST 与 OpenAI 兼容 API
- 支持 NPU 与 iGPU（HIP EP 后端）全 SoC 执行，无需独立 GPU
- NPU 后端设计全开源（引擎、NPU 内核、权重转换器）
- 支持长上下文至 256k tokens，运行时体积 17 MB

## 适用场景

- 在 Ryzen AI PC 上离线私密地运行和对话 LLM/VLM
- 通过 OpenAI 兼容 API 把本地 NPU 推理接入自己的应用
- 在中国大陆网络环境下用 --modelscope 从 ModelScope 下载模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: FastFlowLM runs LLMs with **Vision**, **Audio**, **Embedding**, and **MoE** support on AMD Ryzen™ AI, on both the **
> L103: - 🧰 Simple CLI and API (REST and OpenAI API)
> L110: - **Dedicated to AMD Ryzen™ AI** — runs on the NPU and the iGPU for full SoC support, no discrete GPU needed

## 星数曲线

```mermaid
xychart-beta
    title "ROCm/FastFlowLM 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2032 --> 2152
    line [2042, 2043, 2048, 2053, 2055, 2056, 2064, 2072, 2075, 2079, 2086, 2091, 2094, 2100, 2102, 2107, 2112, 2114, 2115, 2116, 2121, 2142, 2142]
```

2026-11-12 2,042 → 2026-12-11 2,142（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b68f53dd0e37` · [字段定义](../../DATASET.md)*
