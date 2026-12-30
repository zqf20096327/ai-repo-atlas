# xixihhhh/hotclip

⭐ 635 · TypeScript · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/xixihhhh/hotclip) · [官网](https://xixihhhh.github.io/hotclip/) · 个人维护 · 中文 README

**给内容创作者本地把长视频/直播回放切成竖屏短视频的工具**

Electron 桌面应用（Win/macOS/Linux 安装包）加 CLI 与 14 工具 MCP 服务器：导入本地视频或 YouTube/Bilibili 等链接，本地词级转写（SenseVoice/Paraformer/FireRedASR2 等三档 CPU 引擎或 BYOK 云端）加 10 信号多模态证据（弹幕、直播聊天、响度、动作等）选出高光片段，输出 9:16 竖屏、动态字幕、封面与发布文案，支持导出剪映草稿、FCPXML、EDL。全程本地运行，不上传、无水印、无账号；AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 信号高光检测（ASR、直播聊天、B站/抖音弹幕导入、YouTube 热度）与非连续片段拼接
- 本地词级转写与 12 种动态字幕模板，导出剪映草稿/FCPXML v1.10/CMX3600 EDL
- 14 工具本地 MCP 服务器，可在 Claude Code/Claude Desktop/Cursor 中调用
- 24/7 监视文件夹、任务队列、无头 CLI 支持

## 适用场景

- 把播客、直播回放、网课批量切成竖屏短视频
- 本地处理未发布素材，避免上传云端
- 通过 MCP 让编码代理自动完成切片任务
- 导出剪映/FCPXML 草稿做精修

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L96: 2. **Pick highlights**: Local word-level transcription (or import existing SRT/WebVTT) + 10-signal multimodal evide
> L11: **A free, local-first Opus Clip alternative — no credits, no watermark, no uploads**

## 星数曲线

```mermaid
xychart-beta
    title "xixihhhh/hotclip 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 521 --> 645
    line [531, 532, 542, 543, 546, 549, 554, 560, 567, 573, 574, 577, 579, 582, 585, 586, 595, 596, 598, 602, 607, 612, 615, 620, 625, 631, 635]
```

2026-12-01 531 → 2026-12-30 635（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f7725ae77d1e` · [字段定义](../../DATASET.md)*
