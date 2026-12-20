# altic-dev/FluidVoice

⭐ 13,688 · Swift · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/altic-dev/FluidVoice) · [官网](https://www.fluidvoice.com) · 组织维护

**macOS 本地语音听写应用：设备端转写与本地 AI 文本清理**

开源（GPLv3）的 macOS 听写应用，将语音在设备端转为文本并可选地进行本地清理（去填充词、格式化、按应用应用写作风格）。提供多种本地语音模型（Fluid Speech Pro/Mini/Pico、Parakeet、Qwen3 ASR、Whisper 等）与本地清理模型 Fluid 1.1 Ripple/Splash；可选接入用户自己的云端 AI 做后处理。附 FluidMeet 会议录制与转写、fluidvoice CLI、全局热键、命令模式与编辑模式。本地模型下载后可离线使用；清理模型与 Fluid Speech 需要 Apple Silicon。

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

- 设备端语音识别与本地文本清理，无云端账号或 API key 也可用
- 多种本地 STT 模型可选，覆盖 25–40 种语言
- FluidMeet 本地会议录制、转写、说话人标注与 Markdown/文本/JSON 导出
- CLI 供 Claude Code、Codex 等本地工具读取会议转写

## 适用场景

- 在任意应用中用语音输入并自动清理文字
- 本地录制并转写会议、生成摘要
- 离线环境下进行语音听写与文件转写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12: **Free, private dictation that runs on your device.** Speak into the apps you already use, clean up your words loca
> L70: Two separate steps, both available locally:
> L155: - **Fluid Intelligence** — on-device AI enhancement for smart formatting, context-aware capitalization, and post-p

## 星数曲线

```mermaid
xychart-beta
    title "altic-dev/FluidVoice 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 13131 --> 13738
    line [13181, 13194, 13205, 13218, 13286, 13310, 13330, 13346, 13366, 13389, 13411, 13434, 13452, 13454, 13472, 13480, 13525, 13535, 13547, 13557, 13562, 13577, 13591, 13645, 13671, 13688]
```

2026-11-21 13,181 → 2026-12-20 13,688（+507）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `a2ea415891ff` · [字段定义](../../DATASET.md)*
