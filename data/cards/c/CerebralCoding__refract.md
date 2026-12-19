# CerebralCoding/refract

⭐ 26 · Zig · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/CerebralCoding/refract) · 个人维护

**面向 Apple Silicon 的纯 Zig + Metal 4 本地 LLM 推理引擎**

以 Zig 编写、调用 Apple Metal 4 原生框架的推理引擎，仅支持 macOS 26.0+ Apple Silicon，无 Python/MLX/PyTorch/llama.cpp 依赖。支持 HINT8-PC 纯 8-bit 量化、Qwen4-35B-A3B MoE 与 Qwen3.8-27B 混合架构、视觉塔、推测解码（MTP-1/SuffixDecoding/DFlash-2）、连续批处理，并内置 OpenAI 兼容 HTTP/SSE 服务（refract serve）与聊天 CLI（refract chat）。含纯 Zig 训练/蒸馏与 checkpoint 转换工具。版本号标注 experimental，声明未达到生产可用。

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

- 纯 Zig + Metal 4 实现，运行时仅依赖 Apple 原生框架
- HINT8-PC 8-bit 权重配合 Apple M5 NAX W8A8 原生 int8 执行
- 内置 OpenAI 兼容 HTTP/SSE 服务、聊天 CLI 与 Prometheus /metrics
- 推测解码：DFlash-2、MTP-1、SuffixDecoding 与级联模式

## 适用场景

- 在 Apple Silicon Mac 上本地运行 Qwen 系列大模型
- 通过 OpenAI 兼容接口在本地提供模型服务
- 研究 8-bit 量化与推测解码引擎实现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Hardware-native **Zig + Metal 4** inference and hierarchical autoregressive engine for **Apple Silicon** (`macOS 26.
> L18: > Refract is an **experimental research inference engine** under active development and is **not production-ready**
> L34: - **Pure-Zig OpenAI Serving & Chat (`refract serve` + `refract chat`):** Native HTTP/1.1 + SSE server (`127.0.0.1:8

## 星数曲线

```mermaid
xychart-beta
    title "CerebralCoding/refract 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 21 --> 27
    line [22, 25, 26, 26]
```

2026-12-14 22 → 2026-12-19 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1265d4a887a0` · [字段定义](../../DATASET.md)*
