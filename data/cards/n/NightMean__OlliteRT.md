# NightMean/OlliteRT

⭐ 698 · Kotlin · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/NightMean/OlliteRT) · 个人维护

**把 Android 手机变成 OpenAI 兼容的本地 LLM 推理服务器**

基于 Google LiteRT-LM 运行时的 Android 应用（arm64-v8a，Android 10+），在手机 GPU/CPU/NPU 上运行 .litertlm 模型，并对外提供 OpenAI 与 Anthropic 兼容的 HTTP API。功能包括从 Hugging Face 与 ModelScope 搜索下载模型、内置基准测试、请求日志、Prometheus 指标、Home Assistant REST 控制、bearer token 鉴权与热保护。限制：仅支持 ARM64 设备、不支持 GGUF、聊天模型一次只处理一个请求、工具调用为实验性。提供 APK 下载并可从源码构建。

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

- OpenAI 与 Anthropic 兼容 API（chat/completions、messages、embeddings、音频转录等端点）
- 支持 Google Tensor、Snapdragon、MediaTek Dimensity 部分 NPU 芯片加速
- 应用内搜索 Hugging Face 与 ModelScope 并直接下载模型，支持导入本地 .litertlm 文件
- Prometheus 指标、活动日志、Home Assistant REST API 远程控制

## 适用场景

- 在无网络的本地环境为手机上的应用提供 LLM 推理服务
- 用旧手机为 Home Assistant 提供本地语音命令与对话后端
- 为支持 OpenAI 协议的客户端（Open WebUI、Python、curl 等）提供本地 API 端点
- 在多台手机上测试比较模型性能以选择合适模型

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9:  Turn your Android phone into an OpenAI-compatible API LLM server — fully local, private, and open source
> L24: **Think of it as Ollama for Android.** Pick a model, tap Start, and your phone becomes an LLM server — runs LLMs on
> L105: |`POST`|`/v1/chat/completions`|OpenAI Chat Completions API (streaming + non-streaming)|

## 星数曲线

```mermaid
xychart-beta
    title "NightMean/OlliteRT 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 660 --> 701
    line [664, 663, 665, 667, 668, 669, 673, 677, 678, 679, 680, 681, 683, 684, 686, 687, 688, 689, 691, 695, 696, 698]
```

2026-12-03 664 → 2027-01-01 698（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ea70c7d833a1` · [字段定义](../../DATASET.md)*
