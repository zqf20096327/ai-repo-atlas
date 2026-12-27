# NightMean/OlliteRT

⭐ 691 · Kotlin · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/NightMean/OlliteRT) · 个人维护

**把 Android 手机变成 OpenAI 兼容的本地 LLM 推理服务器**

基于 Google LiteRT-LM 运行时的 Android 应用：在手机 GPU/CPU 上加载模型，通过局域网提供 OpenAI 与 Anthropic 兼容的 HTTP API。支持从 Hugging Face/ModelScope 下载模型或导入本地 .litertlm 文件，具备多模态（视觉/音频）、流式输出、实验性工具调用、内置基准测试、请求日志、Prometheus 指标与 Home Assistant REST API。限制：仅 arm64-v8a 设备、单模型单请求串行、不支持 GGUF、token 计数为估算值。提供 APK 安装包与源码构建说明。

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

- OpenAI 与 Anthropic 双兼容 API（chat/completions、messages 等 20+ 端点）
- 多模态支持：视觉、音频、thinking、流式与实验性工具调用
- 内置模型基准测试与请求/响应日志
- Prometheus 指标端点与 Home Assistant 远程控制集成

## 适用场景

- 在局域网内为 Open WebUI、Home Assistant 等客户端提供本地 LLM 后端
- 用闲置手机替代常驻 GPU 服务器运行小模型
- 在手机上测试对比不同模型的推理表现

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L9:  Turn your Android phone into an OpenAI-compatible API LLM server — fully local, private, and open source
> L24: **Think of it as Ollama for Android.** Pick a model, tap Start, and your phone becomes an LLM server — runs LLMs on

## 星数曲线

```mermaid
xychart-beta
    title "NightMean/OlliteRT 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 651 --> 692
    line [654, 657, 658, 662, 664, 663, 665, 667, 668, 669, 673, 677, 678, 679, 680, 681, 683, 684, 686, 687, 688, 689, 689]
```

2026-11-28 654 → 2026-12-27 689（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7f7b4da8fa3d` · [字段定义](../../DATASET.md)*
