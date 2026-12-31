# NightMean/OlliteRT

⭐ 696 · Kotlin · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/NightMean/OlliteRT) · 个人维护

**把 Android 手机变成 OpenAI 兼容的本地 LLM 推理服务器**

基于 Google LiteRT-LM 运行时的 Android 应用：在手机 GPU/CPU/NPU 上运行 .litertlm 格式模型，并以 OpenAI 兼容 HTTP API 与 Anthropic Messages API 在局域网提供服务。支持从 Hugging Face 与 ModelScope 搜索下载模型、内置基准测试、请求日志、Prometheus 指标与 Home Assistant REST API。限制：仅 arm64-v8a、单模型单请求、不支持 GGUF。通过 GitHub Release 提供 APK，可从源码构建。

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

- OpenAI 与 Anthropic 兼容 API，支持流式、多模态与工具调用（实验性）
- 支持 Google Tensor、Snapdragon、MediaTek Dimensity 部分芯片的 NPU 加速
- Prometheus 指标与 Home Assistant REST API 远程监控与控制
- 内置基准测试对比设备上的模型表现

## 适用场景

- 把闲置手机作为局域网内本地 LLM 服务器
- 为 Home Assistant 提供本地语音与对话后端
- 在手机上对比测试多个本地模型的推理表现

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9:  Turn your Android phone into an OpenAI-compatible API LLM server — fully local, private, and open source
> L24: **Think of it as Ollama for Android.** Pick a model, tap Start, and your phone becomes an LLM server — runs LLMs on

## 星数曲线

```mermaid
xychart-beta
    title "NightMean/OlliteRT 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 659 --> 699
    line [662, 664, 663, 665, 667, 668, 669, 673, 677, 678, 679, 680, 681, 683, 684, 686, 687, 688, 689, 691, 695, 696]
```

2026-12-02 662 → 2026-12-31 696（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e85972c048da` · [字段定义](../../DATASET.md)*
