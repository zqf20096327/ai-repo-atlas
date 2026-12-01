# blessingmwiti/whisper-to-invoice

⭐ 10 · Kotlin · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/blessingmwiti/whisper-to-invoice) · [官网](https://play.google.com/store/apps/details?id=com.whispertoinvoice.app) · 个人维护

**为小微商户提供的离线语音开票 Android 应用**

完全离线运行的 Android 应用：用户口述销售内容，Gemma 4 E2B 在设备端通过单次推理完成转录并抽取发票字段（客户、日期、行项目、币种、税额），生成 A4 PDF 后可一键经 WhatsApp 分享。所有数据留在设备上，首次启动需下载约 2.6 GB 模型。项目为 Google AI Edge Gallery 的 fork，复用其模型加载、录音 UI 与模型管理组件。构建方式为 git clone 源码并用 Gradle 打包，要求 Android 12+ 与 4 GB+ 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemma 4 E2B 经 Google AI Edge LiteRT 在设备端完成语音转录与字段抽取
- 单次多模态推理调用，无需独立语音转文字步骤
- 设备端生成 PDF 发票并支持 WhatsApp 一键分享
- 发票历史本地保存，可随时重发

## 适用场景

- 流动商贩口述交易即时生成发票
- 网络不稳定环境下离线开具专业发票
- 财务数据不出设备隐私场景下的开票

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L9: Whisper to Invoice is a fully offline Android app for small business owners anywhere in the world. Describe a sale o
> L36: The app uses **Gemma 4 E2B** (2 billion parameter, instruction-tuned) running fully on-device via Google AI Edge Li

## 星数曲线

```mermaid
xychart-beta
    title "blessingmwiti/whisper-to-invoice 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-29 10 → 2026-12-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3a111566d5d1` · [字段定义](../../DATASET.md)*
