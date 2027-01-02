# NightMean/OlliteRT

⭐ 701 · Kotlin · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/NightMean/OlliteRT) · 个人维护

**把 Android 手机变成 OpenAI 兼容的本地 LLM 推理服务器**

Android 应用，基于 Google LiteRT-LM 运行时在手机的 GPU/CPU/NPU 上运行 LLM，并在局域网提供 OpenAI 兼容及 Anthropic Messages 兼容的 HTTP API。应用内置模型搜索与下载（Hugging Face/ModelScope）、嵌入、语音转文字/文字转语音、基准测试、请求日志、Prometheus 指标与 Home Assistant REST 控制。限制：仅 arm64-v8a 设备、仅支持 .litertlm 格式（不支持 GGUF）、单聊天模型串行请求、tool calling 为实验性。面向希望在本地设备上运行和接入 LLM 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在手机 NPU/GPU/CPU 上经 LiteRT-LM 运行 LLM，输出 OpenAI 兼容 HTTP API
- 支持嵌入、STT/TTS 模型与聊天模型并行运行
- Prometheus 指标（/metrics）与 Home Assistant REST API 远程控制
- 内置基准测试与每模型推理配置、bearer token 认证

## 适用场景

- 把旧手机变成局域网内的本地 LLM 服务器，供其他应用调用
- 给 Home Assistant 接入本地语音命令与对话模型
- 在手机上对比不同模型的推理表现以选择合适模型

## 场景标签

`模型评测` `语音合成` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L9:  Turn your Android phone into an OpenAI-compatible API LLM server — fully local, private, and open source
> L24: **Think of it as Ollama for Android.** Pick a model, tap Start, and your phone becomes an LLM server — runs LLMs on
> L146: - **No GGUF support** — only `.litertlm` models are supported (LiteRT runtime limitation). Models are available on

## 星数曲线

```mermaid
xychart-beta
    title "NightMean/OlliteRT 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 660 --> 701
    line [663, 665, 667, 668, 669, 673, 677, 678, 679, 680, 681, 683, 684, 686, 687, 688, 689, 691, 695, 696, 698, 698]
```

2026-12-04 663 → 2027-01-02 698（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0dadc98519f8` · [字段定义](../../DATASET.md)*
