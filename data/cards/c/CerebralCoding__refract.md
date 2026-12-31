# CerebralCoding/refract

⭐ 35 · Zig · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/CerebralCoding/refract) · 个人维护

**面向 Apple Silicon 的纯 Zig+Metal LLM 推理引擎**

以纯 Zig 编写、通过 Metal 4 原生框架运行的 LLM 推理引擎，面向 macOS 26.0+ 的 Apple Silicon 设备。支持 HINT8-PC 纯 8 比特量化权重与 M5 NAX 加速器执行、多种自托管模型架构（密集/MoE/分层 PHOTON）、推测解码与连续批处理，提供 OpenAI 兼容的 HTTP/SSE 服务与聊天 CLI。运行时仅依赖 Apple 原生框架，不含 Python/PyTorch/llama.cpp。声明为实验性预发布软件，1.0 前接口与格式可能变更，模型权重需从 Hugging Face 单独获取。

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

- 纯 Zig + Metal 4 实现，零 Python/PyTorch/MLX/llama.cpp 依赖
- HINT8-PC 纯 8 比特量化与 Apple M5 NAX W8A8 执行
- OpenAI 兼容 HTTP/SSE 服务（refract serve）与聊天 CLI
- 支持推测解码（DFlash-2 + SuffixDecoding/MTP）与连续批处理

## 适用场景

- 在 Apple Silicon Mac 上本地运行量化 LLM 并提供 OpenAI 兼容 API
- 研究 8 比特量化与推测解码在 Metal 上的实现
- 带视觉塔的多模态模型本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Hardware-native **Zig + Metal 4** inference and hierarchical autoregressive engine for **Apple Silicon** (`macOS 26.
> L19: > Refract is an **experimental research inference engine** under active development and is **not production-ready**
> L35: - **Pure-Zig OpenAI Serving & Chat (`refract serve` + `refract chat`):** Native HTTP/1.1 + SSE server (`127.0.0.1:8

## 星数曲线

```mermaid
xychart-beta
    title "CerebralCoding/refract 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 21 --> 36
    line [22, 25, 26, 27, 29, 31, 34, 35, 35]
```

2026-12-14 22 → 2026-12-31 35（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `228c32eb2c1a` · [字段定义](../../DATASET.md)*
