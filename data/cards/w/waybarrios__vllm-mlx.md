# waybarrios/vllm-mlx

⭐ 1,693 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/waybarrios/vllm-mlx) · [官网](https://vllm-mlx.is-a.dev/) · 个人维护

**给 Apple Silicon 用户提供兼容 OpenAI/Anthropic API 的本地推理服务器**

面向 Apple Silicon Mac 的 MLX 原生推理服务器，单进程同时暴露 OpenAI `/v1/*` 与 Anthropic `/v1/messages` API。支持连续批处理、分页/前缀/SSD 分层 KV 缓存、多模态（文本/图像/视频/音频）、TTS/STT、嵌入与重排序端点、MCP 工具调用与 JSON Schema 结构化输出。通过 pip 安装，Python 3.10+，仅限 M 系列芯片 Metal 加速，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单进程提供 OpenAI 与 Anthropic 双 API 兼容端点
- 连续批处理、分页 KV 缓存、SSD 分层缓存与 warm prompts 预加载
- 多模态：视觉模型、音频输入、11 种音色 TTS 与 Whisper 家族 STT
- 内置 Prometheus 指标端点与 bench-serve 基准工具

## 适用场景

- 在 Mac 上本地运行 LLM 并通过 OpenAI SDK 调用
- 让 Claude Code 等编码 CLI 接入本地模型
- 本地部署视觉、语音、嵌入多模态服务

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L16: A vLLM-style inference server for Apple Silicon Macs. Unlike `Ollama` or `mlx-lm` used directly, it ships **continu
> L70: - **OpenAI-compatible**: `/v1/chat/completions`, `/v1/completions`, `/v1/embeddings`, `/v1/rerank`, `/v1/responses`
> L100: - Apple Silicon only (M1, M2, M3, M4, M5) with Metal kernels via MLX

## 星数曲线

```mermaid
xychart-beta
    title "waybarrios/vllm-mlx 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1658 --> 1696
    line [1662, 1661, 1662, 1663, 1664, 1663, 1666, 1670, 1671, 1672, 1673, 1675, 1674, 1676, 1677, 1680, 1679, 1681, 1688, 1690, 1692, 1693]
```

2026-12-01 1,662 → 2026-12-30 1,693（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d389775da5db` · [字段定义](../../DATASET.md)*
