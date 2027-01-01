# xixihhhh/hotclip

⭐ 635 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/xixihhhh/hotclip) · [官网](https://xixihhhh.github.io/hotclip/) · 个人维护 · 中文 README

**本地优先的长视频切片与字幕校对审片桌面工具**

Electron 桌面应用与 CLI，面向播客/直播/课程等长视频创作者：导入本地文件或 YouTube/Bilibili/Twitch 等 URL，经本地词级转写加 10 类多模态信号（ASR、弹幕、直播聊天等）生成带传播分与理由的候选切片，支持多段拼接与 9:16 竖版重构；字幕更正锁定剪点，导出 FCPXML、剪映草稿、EDL、review.html 审片页及 shot-manifest.json；提供 16 工具 MCP server 与发布草稿桥。AGPL-3.0，无水印无账号。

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

- 10 信号多模态高光检测（ASR+弹幕+直播聊天+YouTube 热度图），输出传播分/开头钩子/理由
- 字幕更正锁定剪点，新版导出需重新批准，离线 review.html 审片
- 导出剪映草稿、FCPXML v1.10、CMX3600 EDL 与 shot-manifest.json v1.0
- 16 工具零克隆 MCP server、24/7 监视文件夹与无头 CLI

## 适用场景

- 把播客、直播回放切成竖版短视频并自动加字幕
- 校对字幕时保持剪点与帧数不变并离线审片
- 通过 MCP 让编码代理自动批量产出切片
- 导出剪映/FCPXML 工程做后续精剪

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: # HotClip · Local video clipping and cut-locked caption review
> L112: 2. **Pick highlights**: Local word-level transcription (or import existing SRT/WebVTT) + 10-signal multimodal evid
> L107: - **Clips while you sleep**: 24/7 watch folder, durable task queue, headless CLI, and zero-clone 16-tool MCP serve

## 星数曲线

```mermaid
xychart-beta
    title "xixihhhh/hotclip 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 533 --> 644
    line [542, 543, 546, 549, 554, 560, 567, 573, 574, 577, 579, 582, 585, 586, 595, 596, 598, 602, 607, 612, 615, 620, 625, 631, 635, 635]
```

2026-12-03 542 → 2027-01-01 635（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `de83c93d03b2` · [字段定义](../../DATASET.md)*
