# NightMean/OlliteRT

⭐ 687 · Kotlin · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/NightMean/OlliteRT) · 个人维护

**把 Android 手机变成 OpenAI 兼容的本地 LLM 服务器**

基于 Google LiteRT-LM 运行时的 Android 应用：在本机 GPU/CPU 上加载 .litertlm 模型，对外提供 OpenAI 与 Anthropic 兼容的 HTTP API（含流式、音频转录端点）。支持从 Hugging Face/ModelScope 下载模型、导入本地文件、内置基准测试、请求日志、Prometheus 指标与 Home Assistant REST 控制。限制：仅 arm64-v8a 设备、单模型单请求排队、不支持 GGUF、无 logprobs/LoRA 等运行时特性。通过 GitHub 提供 APK 安装包，也可从源码构建。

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

- OpenAI 与 Anthropic 兼容 API，含流式输出与音频转录端点
- 从 Hugging Face/ModelScope 下载模型或导入本地 .litertlm 文件
- 内置基准测试、请求日志与 Prometheus 指标（29 项）/Home Assistant REST API
- 全本地运行：无云端、无 API key、无遥测，支持开机自启与空闲卸载

## 适用场景

- 用闲置旧手机在局域网内搭建本地 LLM 服务
- 给 Open WebUI、Home Assistant 等兼容 OpenAI 的客户端提供本地推理后端
- 在设备上对比测试多个模型的推理表现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9:  Turn your Android phone into an OpenAI-compatible API LLM server — fully local, private, and open source
> L24: **Think of it as Ollama for Android.** Pick a model, tap Start, and your phone becomes an LLM server — runs LLMs on

## 星数曲线

```mermaid
xychart-beta
    title "NightMean/OlliteRT 星数(近 24 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 641 --> 691
    line [645, 647, 649, 651, 654, 657, 658, 662, 664, 663, 665, 667, 668, 669, 673, 677, 678, 679, 680, 681, 683, 684, 686, 687]
```

2026-11-22 645 → 2026-12-21 687（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `879a9fbb1d20` · [字段定义](../../DATASET.md)*
