# altic-dev/FluidVoice

⭐ 13,472 · Swift · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/altic-dev/FluidVoice) · [官网](https://www.fluidvoice.com) · 组织维护

**macOS 本地语音听写应用：设备端转录与 AI 文本清理**

开源（GPLv3）的 macOS 听写应用，将本地语音模型转录与本地文本清理结合：Fluid Speech（Pro/Mini/Pico）负责音频转文字，Fluid 1.1（Ripple/Splash）在设备上去除填充词、格式化列表并应用写作风格，也可接入用户自己的云端 AI 提供商。附带 FluidMeet 本地会议录制/转录/摘要、CLI 检索会议记录、全局热键、Command/Edit Mode、多应用配置。需 macOS 15+；本地 Fluid Speech 与清理模型要求 Apple Silicon，Intel Mac 用 Whisper/Apple Speech。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 下载:GitHub Release 附件 累计 354,796(60 个 release)

## 能力要点

- 本地转录+本地清理双步骤，可选接入云端 AI 提供商
- FluidMeet 本地会议录制、实时字幕与说话人标注
- 内置 fluidvoice CLI，可列表/搜索会议并向 Claude Code 等工具开放转录
- 支持 Fluid Speech、Parakeet、Qwen3 ASR、Nemotron、Whisper 等多种语音模型

## 适用场景

- 在任意应用中语音输入并自动清理格式
- 无机器人地本地录制并转录会议
- 让编码 agent 读取会议记录做后续处理

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12: **Free, private dictation that runs on your device.** Speak into the apps you already use, clean up your words loca
> L72: 1. **Fluid Speech** turns your audio into text. Choose Pro for accuracy, Mini for a smaller download, or Pico for t
> L159: - **Multiple Speech Models** — Fluid Speech Pro, Mini, and Pico; Nemotron Speech 3.5; Parakeet; Qwen3 ASR; Cohere 

## 星数曲线

```mermaid
xychart-beta
    title "altic-dev/FluidVoice 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 12333 --> 13575
    line [12436, 12903, 12944, 12965, 12984, 13006, 13035, 13075, 13101, 13119, 13138, 13159, 13181, 13194, 13205, 13218, 13286, 13310, 13330, 13346, 13366, 13389, 13411, 13434, 13452, 13454, 13472]
```

2026-11-07 12,436 → 2026-12-07 13,472（+1,036）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3e4166ab320f` · [字段定义](../../DATASET.md)*
