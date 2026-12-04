# altic-dev/FluidVoice

⭐ 13,434 · Swift · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/altic-dev/FluidVoice) · [官网](https://www.fluidvoice.com) · 组织维护

**macOS 端本地语音听写应用：设备端转写与本地文本清理**

开源（GPLv3）的 macOS 听写应用，将用户语音经本地语音识别模型转为文本，可选经本地 Fluid Intelligence 模型清理（去填充词、格式化列表、按应用设定写作风格），并可插入到任意应用。语音模型支持 Fluid Speech Pro/Mini/Pico、Parakeet、Qwen3 ASR、Whisper 等；本地清理需 Apple Silicon。附带 FluidMeet 会议录制转写、CLI 查询接口、Command/Edit 模式。Intel Mac 仅可用 Whisper/Apple Speech。Windows/iPhone 为 beta，Linux 为早期 beta，Android 排队中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 下载:GitHub Release 附件 累计 354,796(60 个 release)

## 能力要点

- 本地语音识别与本地文本清理，默认数据不出设备
- 多款可选本地 STT 模型（Fluid Speech、Parakeet、Qwen3 ASR、Whisper 等）
- FluidMeet 本地会议录制、转写、说话人标注与摘要导出
- fluidvoice CLI 供终端及编码 Agent 读取会议记录

## 适用场景

- 在各应用中用语音替代键盘输入并自动整理措辞
- 本地录制和转写线上/线下会议并生成纪要
- 语音控制 Mac 执行快捷指令与系统操作

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12: **Free, private dictation that runs on your device.** Speak into the apps you already use, clean up your words loca
> L72: 1. **Fluid Speech** turns your audio into text. Choose Pro for accuracy, Mini for a smaller download, or Pico for t
> L155: - **Fluid Intelligence** — on-device AI enhancement for smart formatting, context-aware capitalization, and post-p

## 星数曲线

```mermaid
xychart-beta
    title "altic-dev/FluidVoice 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 12337 --> 13533
    line [12633, 12647, 12436, 12903, 12944, 12965, 12984, 13006, 13035, 13075, 13101, 13119, 13138, 13159, 13181, 13194, 13205, 13218, 13286, 13310, 13330, 13346, 13366, 13389, 13411, 13434]
```

2026-11-01 12,633 → 2026-12-04 13,434（+801）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `de5d5fb0546b` · [字段定义](../../DATASET.md)*
