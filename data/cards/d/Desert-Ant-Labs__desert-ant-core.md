# Desert-Ant-Labs/desert-ant-core

⭐ 477 · Swift · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/Desert-Ant-Labs/desert-ant-core) · [官网](https://desertant.com)

**给移动/桌面/Web 应用提供全离线端侧 AI 能力的多模型 SDK**

Desert Ant Core 是一组端侧 AI SDK 与模型集合，通过 Swift、Kotlin、JavaScript/TypeScript SDK 提供 18 个模型：语音识别（25 语言、词级时间戳）、语音增强、PII 脱敏、表情推荐、语言/说话人识别、NSFW 检测、照片理解、音乐分析等，全部在设备上运行，文本音频图像不出设备。运行时基于 Core ML、LiteRT 与 WebAssembly，模型权重公开在 Hugging Face，首次使用时下载并按 SDK 版本锁定 revision。生产环境需在 platform.desertant.com 获取免费 API key，另有 macOS/Linux CLI 可供终端使用。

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

- 18 个端侧模型覆盖语音、图像、文本任务，数据不出设备
- Swift/Kotlin/JS 三语言 SDK，浏览器经 WebAssembly + LiteRT.js 运行
- 模型权重公开于 Hugging Face，SDK 版本锁定 model revision 并校验下载
- 提供 macOS/Linux CLI，命令间以 JSON 传递，可写 skill 供编码 agent 调用

## 适用场景

- 在 iOS/Android 应用内做离线语音转写与说话人分离
- 在客户端本地完成 PII 检测与文本脱敏
- 在浏览器中做照片理解与内容主题打标
- 用 CLI 从终端转写录音、剪辑、清理音频

## 场景标签

`语音识别` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L9: Add on-device speech recognition, audio cleanup, PII redaction, emoji suggestion, and more to your app, with SDKs fo
> L26: |**Align**|Word-timestamp refinement for any transcript, on device.|Apple · Android · Linux · Windows · Node|SDK Mo
> L42: |**Voz**|On-device speech recognition: transcripts with word-level timestamps, 25 languages.|Apple · Android · Linu

## 星数曲线

```mermaid
xychart-beta
    title "Desert-Ant-Labs/desert-ant-core 星数(近 17 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 452 --> 479
    line [454, 455, 456, 460, 462, 463, 464, 466, 467, 470, 472, 473, 474, 475, 476, 477, 477]
```

2026-11-15 454 → 2026-12-14 477（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `805973c2c5e3` · [字段定义](../../DATASET.md)*
