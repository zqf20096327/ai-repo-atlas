# CerebralCoding/refract

⭐ 34 · Zig · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/CerebralCoding/refract) · 个人维护

**Apple Silicon 上的 Zig+Metal 纯本机 LLM 推理引擎**

以 Zig 编写、直接调用 Apple Metal 4 框架的 LLM 推理引擎，面向 macOS 26.0+ arm64 的 Apple Silicon 设备。支持多种架构的 HINT8-PC 8-bit 量化模型、推测解码（DFlash-2/MTP/Suffix 级联）、连续批处理、视觉塔与 1M 上下文，内置 `refract serve` HTTP/SSE 服务与 `refract chat`，兼容 OpenAI 风格接口与 Jinja2 聊天模板。模型权重不随仓库分发，预转换 checkpoint 发布在 Hugging Face。README 声明为实验性预发布软件，CLI/API/格式可能变更，官方验证平台为 M5 Max/128 GiB。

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

- 纯 Zig + Metal 4 实现，无 Python/MLX/PyTorch/llama.cpp 依赖
- 纯 8-bit HINT8-PC 量化与 M5 NAX W8A8 神经加速器内核
- 推测解码：嵌入式 DFlash-2 + SuffixDecoding/MTP 级联可切换
- `refract serve` 提供 HTTP/SSE OpenAI 风格服务与 Prometheus /metrics

## 适用场景

- 在 Apple Silicon Mac 上本地运行 Qwen/Muse 系列量化模型
- 以 OpenAI 兼容 HTTP 接口在本机对外提供推理服务
- 研究 8-bit 量化与推测解码在统一内存 GPU 上的实现

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L8: Hardware-native **Zig + Metal 4** inference and hierarchical autoregressive engine for **Apple Silicon** (`macOS 26.
> L19: > Refract is an **experimental research inference engine** under active development and is **not production-ready**
> L35: - **Pure-Zig OpenAI Serving & Chat (`refract serve` + `refract chat`):** Native HTTP/1.1 + SSE server (`127.0.0.1:8

## 星数曲线

```mermaid
xychart-beta
    title "CerebralCoding/refract 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 21 --> 35
    line [22, 25, 26, 27, 29, 31, 34, 34]
```

2026-12-14 22 → 2026-12-28 34（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `537deed22158` · [字段定义](../../DATASET.md)*
