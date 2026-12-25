# CerebralCoding/refract

⭐ 29 · Zig · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/CerebralCoding/refract) · 个人维护

**面向 Apple Silicon 的纯 Zig + Metal 4 LLM 推理引擎**

用纯 Zig 与 Metal 4 编写的本地推理引擎，面向 macOS 26.0+ Apple Silicon，支持 HINT8-PC 8-bit 量化、M5 NAX W8A8 执行、连续批量解码与多种推测解码（DFlash-2、SuffixDecoding、MTP-1）。提供 refract serve 的 OpenAI 兼容 HTTP/SSE 服务与 refract chat CLI，支持多模态 image_url 输入、工具调用解析与 Prometheus 指标。通过 Homebrew 安装预编译二进制，也可从源码构建；README 明示为实验性预发布版本，接口与检查点格式在 1.0 前可能变更。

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

- 纯 Zig + Metal 4 实现，运行时仅依赖 Apple 原生框架（无 Python/MLX/PyTorch/llama.cpp）
- HINT8-PC 8-bit 量化与 Apple M5 NAX W8A8 原生执行
- OpenAI 兼容 HTTP/SSE 服务、流式 <think> 分离、工具调用解析与 Prometheus /metrics
- 内嵌推测解码级联（DFlash-2 + SuffixDecoding + MTP-1）与连续批量解码

## 适用场景

- 在 Apple Silicon Mac 上本地运行转换后的 HINT8 检查点模型
- 通过本地 OpenAI 兼容 API 接入自己的应用
- 带视觉塔的模型处理 image_url 多模态输入
- 在 48–64 GiB 统一内存机型上做多并发批量推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Hardware-native **Zig + Metal 4** inference and hierarchical autoregressive engine for **Apple Silicon** (`macOS 26.
> L19: > Refract is an **experimental research inference engine** under active development and is **not production-ready**
> L35: - **Pure-Zig OpenAI Serving & Chat (`refract serve` + `refract chat`):** Native HTTP/1.1 + SSE server (`127.0.0.1:8

## 星数曲线

```mermaid
xychart-beta
    title "CerebralCoding/refract 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 21 --> 30
    line [22, 25, 26, 27, 29]
```

2026-12-14 22 → 2026-12-25 29（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `30eee841fbcb` · [字段定义](../../DATASET.md)*
