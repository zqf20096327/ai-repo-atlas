# altic-dev/FluidVoice

⭐ 13,366 · Swift · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/altic-dev/FluidVoice) · [官网](https://altic.dev/fluid) · 组织维护

**macOS 本地语音听写应用：设备端转写与文本清理**

开源（GPLv3）的 macOS 听写应用，将语音在本地转为文字并可选做本地文本清理（去除口头填充词、格式化列表、按应用套用写作风格）。语音识别与清理模型均下载至设备运行，也支持接入用户自备的云 AI 提供商。附带 FluidMeet 会议录制与转写、命令行工具 fluidvoice、命令模式与编辑模式。macOS 15+ 通过 Homebrew 或 Releases 安装；iOS/Windows/Linux 处于 beta。注意 Fluid Intelligence 本地 AI 运行时为私有维护，不在仓库源码构建内。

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

- 本地两步流程：Fluid Speech 转写 + Fluid 1.1 Ripple/Splash 文本清理
- 多种本地语音模型可选（Fluid Speech、Parakeet、Qwen3 ASR、Whisper 等，覆盖 Apple Silicon 与 Intel）
- FluidMeet 会议转写：实时字幕、说话人标签、摘要与 Markdown/JSON 导出
- fluidvoice CLI 可列出、搜索会议记录并供 Claude Code 等本地工具读取转写

## 适用场景

- 在任意应用中用语音输入并自动清理措辞
- 本地录制会议并生成带说话人标签的转写与摘要
- 让本地编码 agent 通过 CLI 读取会议记录
- 离线或隐私敏感环境下进行文件语音转写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12: **Free, private dictation that runs on your device.** Speak into the apps you already use, clean up your words loca
> L63: Two separate steps, both available locally:
> L83: The macOS app is open source under GPLv3. **Fluid Intelligence is a separate, privately maintained local AI runtime

## 星数曲线

```mermaid
xychart-beta
    title "altic-dev/FluidVoice 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 12343 --> 13459
    line [12570, 12599, 12614, 12633, 12647, 12436, 12903, 12944, 12965, 12984, 13006, 13035, 13075, 13101, 13119, 13138, 13159, 13181, 13194, 13205, 13218, 13286, 13310, 13330, 13346, 13366, 13366]
```

2026-10-29 12,570 → 2026-12-01 13,366（+796）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2b8aaf8d7610` · [字段定义](../../DATASET.md)*
