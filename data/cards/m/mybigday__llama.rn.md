# mybigday/llama.rn

⭐ 1,093 · C · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mybigday/llama.rn) · 组织维护

**React Native 开发者接入 llama.cpp 在设备端运行 LLM 的绑定库**

llama.cpp 的 React Native 绑定，使 iOS/Android 应用在设备端运行 LLM 推理。API 对齐 llama.cpp server 接口（completion、tokenize、embedding、rerank 等），支持 Metal（iOS）与 Hexagon NPU/OpenCL（Android）加速、多模态（视觉/音频/视频、ASR、实验性 TTS）、基于 Jinja 模板的工具调用、GBNF/JSON Schema 语法约束输出、槽位式并行解码与投机解码。v0.10 起要求 React Native 新架构，预编译产物通过 postinstall 下载并做 SHA-256 校验，亦可选择从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- API 设计对齐 llama.cpp server.cpp（completion/tokenize/embedding/rerank）
- Metal（iOS）、OpenCL 与 Hexagon NPU（Android）设备端加速
- 多模态支持：图像/音频/视频输入、ASR、实验性 TTS 与参考音频声音克隆
- GBNF/JSON Schema 语法采样与槽位并行解码、自动队列管理

## 适用场景

- 在 React Native 应用中离线运行 GGUF 大语言模型
- 在移动端实现语音转文字或图像理解功能
- 需要移动设备端结构化输出与工具调用的本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: React Native binding of llama.cpp - LLM inference in C/C++
> L11: - **GPU/NPU Acceleration**: Metal (iOS), Hexagon NPU (Android, Experimental) for on-device inference
> L117: The binding's design inspired by server.cpp example in llama.cpp:

## 星数曲线

```mermaid
xychart-beta
    title "mybigday/llama.rn 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1075 --> 1093
    line [1076, 1077, 1078, 1080, 1081, 1082, 1083, 1084, 1085, 1087, 1086, 1087, 1088, 1091, 1092, 1092]
```

2026-11-25 1,076 → 2026-12-24 1,092（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `56e963fce2b0` · [字段定义](../../DATASET.md)*
