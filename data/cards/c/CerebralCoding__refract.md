# CerebralCoding/refract

⭐ 31 · Zig · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/CerebralCoding/refract) · 个人维护

**面向 Apple Silicon 的纯 Zig+Metal 本地 LLM 推理引擎**

纯 Zig + Metal 4 实现的推理引擎，面向 macOS 26+ Apple Silicon（在 M5 Max 上验证），支持 HINT8-PC 纯 8 位量化与 M5 NAX int8 执行，可运行 Muse-Glimmer-30B、Qwen4-35B-A3B MoE、Qwen3.8-27B 等模型架构，含视觉塔与 1M/256K 上下文。内置 DFlash-2/MTP 投机解码、连续批处理、KV 量化，提供 OpenAI 兼容 HTTP/SSE 服务（refract serve）与聊天 CLI。运行时仅依赖 Apple 原生框架，需 Zig 0.17.1 与 Xcode Metal 工具链编译；权重不打包，预转换检查点发布于 Hugging Face。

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

- 纯 Zig + Metal 4，零 Python/PyTorch/MLX/llama.cpp 运行时依赖
- HINT8-PC 纯 8 位量化，经 M5 NAX W8A8 int8 原生执行
- 内置 DFlash-2 + SuffixDecoding 与 MTP-N 投机解码、连续批处理
- 提供 OpenAI 兼容 HTTP/SSE 服务、工具调用解析、Prometheus 指标

## 适用场景

- 在 Apple Silicon Mac 本地运行量化 LLM 并生成模型输出
- 部署本地 OpenAI 兼容推理服务
- 研究 PHOTON 层级架构、投机解码与 KV 量化

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L8: Hardware-native **Zig + Metal 4** inference and hierarchical autoregressive engine for **Apple Silicon** (`macOS 26.
> L19: > Refract is an **experimental research inference engine** under active development and is **not production-ready**
> L29: - **Runtime Dependencies:** Native Apple frameworks only (`Metal`, `Foundation`, `ImageIO`, `CoreGraphics`, `CoreFo

## 星数曲线

```mermaid
xychart-beta
    title "CerebralCoding/refract 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 21 --> 32
    line [22, 25, 26, 27, 29, 31]
```

2026-12-14 22 → 2026-12-26 31（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a7a6c36c3aec` · [字段定义](../../DATASET.md)*
