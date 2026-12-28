# ROCm/FastFlowLM

⭐ 2,239 · C++ · 推送 2026-12-27 · [GitHub](https://github.com/ROCm/FastFlowLM) · [官网](http://fastflowlm.com/) · 组织维护

**在 AMD Ryzen AI NPU/iGPU 上本地运行 LLM 的运行时**

FastFlowLM（FLM）是面向 AMD Ryzen AI 平台（NPU 与 iGPU）的本地 LLM 运行时，支持文本、视觉、音频、嵌入与 MoE 模型，上下文最长 256k tokens。提供单命令 CLI（flm run/pull/serve）、本地服务器（默认端口 52625）以及 REST 和 OpenAI 兼容 API。Windows 提供 .msi 安装包，Linux 需 glibc 2.39+ 并安装 ROCm 7.2.2 相关库；要求 NPU 驱动 32.0.203.311 及以上。NPU 后端源码在 flm-dev-kit/ 中开源，另有 CMake 源码构建流程。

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

- 17 MB 运行时，支持 NPU 与 iGPU 全 SoC 运行
- CLI、本地 Server 与 REST/OpenAI 兼容 API
- NPU 后端（引擎、内核、权重转换器）在 flm-dev-kit/ 开源
- 可通过 --modelscope 从 ModelScope 下载模型

## 适用场景

- 在 Ryzen AI 笔记本上离线运行本地大模型对话
- 为本地应用提供 OpenAI 兼容的 NPU 推理服务
- 通过 NPU 跑翻译、转录等本地 AI 任务而不占用独显

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: FastFlowLM runs LLMs with **Vision**, **Audio**, **Embedding**, and **MoE** support on AMD Ryzen™ AI, on both the *
> L112: - 🧰 Simple CLI and API (REST and OpenAI API)
> L119: - **Dedicated to AMD Ryzen™ AI** — runs on the NPU and the iGPU for full SoC support, no discrete GPU needed

## 星数曲线

```mermaid
xychart-beta
    title "ROCm/FastFlowLM 星数(近 26 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2087 --> 2252
    line [2100, 2102, 2107, 2112, 2114, 2115, 2116, 2121, 2142, 2144, 2150, 2154, 2156, 2159, 2161, 2167, 2173, 2181, 2194, 2211, 2218, 2226, 2227, 2234, 2239, 2239]
```

2026-11-29 2,100 → 2026-12-28 2,239（+139）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d182b4df5c2b` · [字段定义](../../DATASET.md)*
