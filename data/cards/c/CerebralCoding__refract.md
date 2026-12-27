# CerebralCoding/refract

⭐ 34 · Zig · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/CerebralCoding/refract) · 个人维护

**Apple Silicon 上的纯 Zig+Metal LLM 推理引擎**

面向 macOS 26.0+ arm64 的实验性推理引擎，以纯 Zig 与 Metal 4 实现，无需 Python/PyTorch/MLX/llama.cpp 依赖。支持多款架构（自研 Muse-Glimmer、Qwen MoE 与混合架构、PHOTON 层级架构），提供纯 8-bit HINT8-PC 权重、投机解码（DFlash-2 + MTP 级联）、内置视觉塔、OpenAI 兼容 HTTP/SSE 服务与聊天 CLI。README 明确标注为预发布实验软件，接口与检查点格式在 1.0 前可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Zig + Metal 4 实现，零 Python/JS/MLX/PyTorch/llama.cpp 运行时依赖
- HINT8-PC 纯 8-bit 量化权重利用 Apple M5 NAX W8A8 硬件执行
- 内置 DFlash-2 + SuffixDecoding/MTP 投机解码与连续批处理解码
- refract serve 提供 OpenAI 兼容 HTTP/SSE 服务、工具调用解析与 Prometheus 指标

## 适用场景

- 在 Apple Silicon Mac 本地运行 8-bit 量化大模型推理
- 为支持的工具调用与多模态输入搭建本地 OpenAI 兼容服务
- 研究层级 PHOTON 架构与投机解码级联

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Hardware-native **Zig + Metal 4** inference and hierarchical autoregressive engine for **Apple Silicon** (`macOS 26.
> L19: > Refract is an **experimental research inference engine** under active development and is **not production-ready**
> L35: - **Pure-Zig OpenAI Serving & Chat (`refract serve` + `refract chat`):** Native HTTP/1.1 + SSE server (`127.0.0.1:8

## 星数曲线

```mermaid
xychart-beta
    title "CerebralCoding/refract 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 21 --> 35
    line [22, 25, 26, 27, 29, 31, 34]
```

2026-12-14 22 → 2026-12-27 34（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `121986bba483` · [字段定义](../../DATASET.md)*
