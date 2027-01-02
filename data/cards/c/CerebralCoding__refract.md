# CerebralCoding/refract

⭐ 35 · Zig · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/CerebralCoding/refract) · 个人维护

**面向 Apple Silicon 的 Zig+Metal 4 本地 LLM 推理引擎**

以纯 Zig 编写、调用 Apple Metal 4 与 M5 NAX 的本地推理引擎，支持多种架构的预转换 8-bit 权重（含 MoE、视觉塔、投机解码草案器），提供 RFRT v1 二进制权重格式与零拷贝 mmap 加载；内置 HTTP/SSE 服务（refract serve）与聊天 CLI，暴露 /v1/models 等端点并兼容 OpenAI 风格请求，附带工具调用解析与 Prometheus 指标。仅支持 macOS 26.0+ Apple Silicon，README 明示为实验性预发布软件，未达 1.0 前 API 与权重格式可能变更。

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

- 纯 Zig + Metal 4 实现，运行时仅依赖 Apple 原生框架，无 Python/PyTorch/llama.cpp 依赖
- HINT8-PC 纯 8-bit 量化与 M5 NAX W8A8 执行、INT8 KV cache
- 内置 HTTP/SSE 推理服务与聊天 CLI，支持连续批处理与 DFlash-2/MTP 投机解码
- 统一 RFRT v1 权重格式，预转换 checkpoint 发布在 Hugging Face

## 适用场景

- 在 Apple Silicon Mac 上本地运行大语言模型推理
- 通过本地 HTTP 端点向应用提供模型服务
- 研究 8-bit 量化、投机解码与 MoE 推理实现

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L8: Hardware-native **Zig + Metal 4** inference and hierarchical autoregressive engine for **Apple Silicon** (`macOS 26.
> L36: - **Pure-Zig OpenAI Serving & Chat (`refract serve` + `refract chat`):** Native HTTP/1.1 + SSE server (`127.0.0.1:8

## 星数曲线

```mermaid
xychart-beta
    title "CerebralCoding/refract 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 21 --> 36
    line [22, 25, 26, 27, 29, 31, 34, 35, 35]
```

2026-12-14 22 → 2027-01-02 35（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `65b864f3eea4` · [字段定义](../../DATASET.md)*
