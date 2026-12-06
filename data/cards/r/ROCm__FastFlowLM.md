# ROCm/FastFlowLM

⭐ 2,115 · C++ · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/ROCm/FastFlowLM) · [官网](http://fastflowlm.com/) · 组织维护

**在 AMD Ryzen AI NPU/iGPU 上本地运行 LLM 的运行时**

FastFlowLM（FLM）是面向 AMD Ryzen AI 芯片（XDNA2 NPU，覆盖 Strix、Strix Halo、Kraken、Gorgon Point）的本地 LLM 运行时，支持 NPU 与 iGPU 双后端，提供 Vision、Audio、Embedding、MoE 模型支持，上下文最长 256k token。用户通过 CLI 命令或本地服务器（端口 52625，兼容 REST 与 OpenAI API）运行模型，模型从 HuggingFace 下载。Windows 提供 MSI 安装包，Linux 有指南；源码构建需 CMake/C++20。编排代码与 NPU 后端源码为 MIT 许可，NPU 二进制内核采用专有但免费再分发的许可。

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

- 17 MB 轻量运行时，单命令运行模型（flm run）
- NPU 与 iGPU 双后端，完整 SoC 支持，无需独立 GPU
- Server Mode 兼容 REST 与 OpenAI API，支持自动模型切换
- NPU 后端设计（引擎、内核、权重转换器）已开源于 flm-dev-kit/

## 适用场景

- 在 Ryzen AI 笔记本上离线运行本地 LLM/VLM
- 通过 OpenAI 兼容 API 在本地接入自建应用
- 在 NPU 上运行机器人 VLA 策略模型（如 SmolVLA）

## 场景标签

 · 领域:AI 推理运行时/边缘计算

## 证据(README 行号)

> L9: FastFlowLM runs LLMs with **Vision**, **Audio**, **Embedding**, and **MoE** support on AMD Ryzen™ AI, on both the **
> L95: - 🧰 Simple CLI and API (REST and OpenAI API)
> L124: - Inspired by the widely adopted llama.cpp and Ollama

## 星数曲线

```mermaid
xychart-beta
    title "ROCm/FastFlowLM 星数(近 24 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1971 --> 2128
    line [1984, 2030, 2037, 2041, 2042, 2043, 2048, 2053, 2055, 2056, 2064, 2072, 2075, 2079, 2086, 2091, 2094, 2100, 2102, 2107, 2112, 2114, 2115, 2115]
```

2026-11-06 1,984 → 2026-12-06 2,115（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4dc09775f68f` · [字段定义](../../DATASET.md)*
