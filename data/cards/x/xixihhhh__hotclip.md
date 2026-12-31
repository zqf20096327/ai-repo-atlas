# xixihhhh/hotclip

⭐ 635 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/xixihhhh/hotclip) · [官网](https://xixihhhh.github.io/hotclip/) · 个人维护 · 中文 README

**本地优先的长视频 AI 切片与字幕校对工具，面向内容创作者**

本地运行的桌面/CLI 工具：从长视频（播客、直播回放、课程等）中自动提名高光片段并导出 9:16 竖版短视频，支持词级时间戳字幕校对（校正后锁定剪点）与离线审片（每版导出需重新批准）。机制包括 10 信号高光检测（ASR、直播聊天、B 站/抖音弹幕、YouTube 热度）、本地 VAD 验证词时间线、多段拼接、12 种动效字幕模板、EBU R128 响度母带，并可导出 Jianying 草稿/FCPXML/EDL。AGPL-3.0，无水印无账号；转录可选本地 ASR 或自带密钥的云服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 信号多模态高光检测（ASR + 直播聊天 + 弹幕导入 + 热度）
- 字幕校正锁定剪点，新审片目录要求重新批准
- 三个本地 CPU 友好 ASR 引擎（SenseVoice/Paraformer/FireRedASR2）及可选本地 Qwen3-ASR
- 导出 Jianying/CapCut 草稿、FCPXML v1.10、CMX3600 EDL 与 shot-manifest.json

## 适用场景

- 把直播回放、播客、课程自动切成竖版短视频
- 校正字幕时不破坏已确认的剪点与帧数
- 离线对比两版导出并核对新版批准状态
- 导出草稿或 EDL 交给专业剪辑软件继续加工

## 场景标签

 · 领域:视频创作工具

## 证据(README 行号)

> L108: 2. **Pick highlights**: Local word-level transcription (or import existing SRT/WebVTT) + 10-signal multimodal evid
> L118:  Pick a transcription engine ② Pick an ASR engine — three local CPU-friendly tiers (SenseVoice / Paraformer / Fire

## 星数曲线

```mermaid
xychart-beta
    title "xixihhhh/hotclip 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 522 --> 645
    line [532, 542, 543, 546, 549, 554, 560, 567, 573, 574, 577, 579, 582, 585, 586, 595, 596, 598, 602, 607, 612, 615, 620, 625, 631, 635, 635]
```

2026-12-02 532 → 2026-12-31 635（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `52576259ffe1` · [字段定义](../../DATASET.md)*
