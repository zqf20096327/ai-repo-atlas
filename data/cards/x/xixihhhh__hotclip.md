# xixihhhh/hotclip

⭐ 635 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/xixihhhh/hotclip) · [官网](https://xixihhhh.github.io/hotclip/) · 个人维护 · 中文 README

**面向创作者的本地优先 AI 视频切片与离线审片桌面工具**

本地运行的视频切片应用，覆盖导入（本地文件或 YouTube/Bilibili/抖音等 URL）、字幕校对、切片候选评分与一键导出垂直 9:16 短视频。核心机制：10 信号多模态证据（ASR、直播弹幕/聊天、运动等）生成带热度分与理由的高光候选；本地 VAD 校验词级时间轴；剪点锁定式字幕修正需重新审批并生成离线 review.html；可导出 FCPXML、EDL、剪映草稿与 14 工具 MCP 服务。提供桌面安装包、CLI 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 信号多模态高光检测（ASR+弹幕+直播聊天+运动等），候选带热度分与理由
- 剪点锁定字幕修正：修正后需重新审批，附离线 review.html 审片流程
- 导出剪映/CapCut 草稿、FCPXML v1.10、CMX3600 EDL 与 shot-manifest.json
- 本地词级转录（SenseVoice/Paraformer/FireRedASR2）与零克隆 14 工具 MCP 服务器

## 适用场景

- 把播客、直播回放、网课长视频切成可发布的竖屏短视频
- 校对字幕时保持剪辑点不变并按版本重新审批
- 给剪辑代理（agent）提供 MCP 工具做无人值守切片
- 导出剪映草稿或 FCPXML 交专业剪辑软件精修

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: # HotClip · Local video clipping and cut-locked caption review
> L24: **10-signal AI highlight detection · 12 motion caption templates · FCPXML v1.10 & offline review · multi-cam podcas
> L91: - **Automatic cuts listen for speech first**: A sub-1MB local VAD detector independently verifies the word timeline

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e06a0bfdcbcb` · [字段定义](../../DATASET.md)*
