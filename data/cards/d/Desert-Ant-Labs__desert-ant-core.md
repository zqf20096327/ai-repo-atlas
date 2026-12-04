# Desert-Ant-Labs/desert-ant-core

⭐ 473 · Swift · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Desert-Ant-Labs/desert-ant-core) · [官网](https://desertant.com) · 组织维护

**给移动/桌面/网页应用的离线端侧 AI 模型 SDK 套件**

提供一组在本机运行的模型（语音识别、降噪、PII 脱敏、图片理解、人脸匹配、话题标注、语言识别等 17 个），通过 Swift、Kotlin、JavaScript/TypeScript 三种 SDK 分发，核心运行时为 Core ML 与 LiteRT（浏览器走 WebAssembly/LiteRT.js），文本、音频与图像数据不离开设备。模型权重公开在 Hugging Face，SDK 首次使用时下载并校验。生产环境需免费 API key；许可为 source-available，规模化使用需商业授权。另有 macOS/Linux 的命令行工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 17 个端侧模型覆盖语音识别、音频清理、PII 脱敏、图像理解、说话人标注等
- Swift/Kotlin/JS 三语言 SDK，支持 iOS/Android/macOS/Web/Node/Linux/Windows
- 模型权重公开于 Hugging Face，SDK 版本锁定模型修订版并校验下载
- 提供 CLI 及 desertant setup，可让 Claude Code、Codex 等编码代理调用

## 适用场景

- 在移动 App 中离线做语音转写与词级时间戳
- 对文本/图片做 PII 检测脱敏且数据不出设备
- 在浏览器端做语言识别、表情符号推荐等轻量推理
- 命令行转写录音、剪辑播客片段、清理音频

## 场景标签

`语音识别` `人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: Add on-device speech recognition, audio cleanup, PII redaction, emoji suggestion, and more to your app, with SDKs fo
> L41: |**Voz**|On-device speech recognition: transcripts with word-level timestamps, 25 languages.|Apple · Android · Linu
> L195: Desert Ant Labs Source-Available License. Most apps can use the SDK for free. At scale, you need a commercial lice

## 星数曲线

```mermaid
xychart-beta
    title "Desert-Ant-Labs/desert-ant-core 星数(近 18 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 391 --> 480
    line [437, 438, 398, 448, 453, 454, 455, 456, 460, 462, 463, 464, 466, 467, 470, 472, 473, 473]
```

2026-11-01 437 → 2026-12-04 473（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d45c9b1d3714` · [字段定义](../../DATASET.md)*
