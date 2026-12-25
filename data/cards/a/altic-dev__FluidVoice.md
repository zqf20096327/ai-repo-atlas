# altic-dev/FluidVoice

⭐ 13,769 · Swift · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/altic-dev/FluidVoice) · [官网](https://www.fluidvoice.com) · 组织维护

**macOS 本地语音听写应用：设备端转录与本地文本清理**

开源（GPLv3）的 macOS 听写应用，将语音在本地转为文本并可选做本地 AI 清理（去口头语、格式化列表、按应用应用写作风格），另提供 FluidMeet 会议记录、Command Mode 语音控制、Edit Mode 改写等功能。转录模型包括 Fluid Speech Pro/Mini/Pico 及 Nemotron、Parakeet、Qwen3 ASR、Whisper 等，多数要求 Apple Silicon；Intel Mac 可用 Whisper 与 Apple Speech。首次下载模型后可离线运行，也可接入用户自选的云 AI 提供商。iPhone/Windows/Linux/Android 有不同阶段的 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 下载:GitHub Release 附件 累计 354,796(60 个 release)

## 能力要点

- 本地两步流程：Fluid Speech 转录 + Fluid 1.1 本地文本清理，无需云账号或 API key
- 支持多种本地语音模型（Fluid Speech、Nemotron、Parakeet、Qwen3 ASR、Whisper 等）
- FluidMeet 会议本地录制、转录、说话人标注，并可导出 Markdown/文本/JSON
- 提供 fluidvoice CLI，供 Claude Code 等本地工具读取会议转录

## 适用场景

- 在不联网的情况下把语音口述转为格式化文本并插入任意应用
- 本地录制并转录会议，按说话人生成带时间戳的记录
- 用语音控制 Mac 启动应用、运行快捷指令等系统操作

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12: **Free, private dictation that runs on your device.** Speak into the apps you already use, clean up your words loca
> L70: Two separate steps, both available locally:
> L72: 1. **Fluid Speech** turns your audio into text. Choose Pro for accuracy, Mini for a smaller download, or Pico for t

## 星数曲线

```mermaid
xychart-beta
    title "altic-dev/FluidVoice 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 13238 --> 13817
    line [13286, 13310, 13330, 13346, 13366, 13389, 13411, 13434, 13452, 13454, 13472, 13480, 13525, 13535, 13547, 13557, 13562, 13577, 13591, 13645, 13671, 13688, 13702, 13717, 13732, 13754, 13769]
```

2026-11-26 13,286 → 2026-12-25 13,769（+483）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `26aab6ef7437` · [字段定义](../../DATASET.md)*
