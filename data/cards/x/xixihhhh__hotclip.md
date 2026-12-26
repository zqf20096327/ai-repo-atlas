# xixihhhh/hotclip

⭐ 620 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/xixihhhh/hotclip) · [官网](https://xixihhhh.github.io/hotclip/) · 个人维护 · 中文 README

**面向创作者的本地 AI 长视频/直播切片工具，一键产出竖屏短视频**

本地运行的 Electron 桌面应用，将长视频、直播回放、播客切为 9:16 竖屏短视频。流程为导入本地文件或平台 URL、本地词级转写加 10 信号多模态证据（ASR、直播聊天、B站/抖音弹幕、YouTube 热度图）选出高光片段、一键导出竖屏剪辑、12 种动态字幕模板、封面、发布文案，并可导出剪映草稿/FCPXML/EDL。全流程本地处理不上传，AGPL-3.0 开源，另提供 12 工具 MCP server 供 agent 调用。桌面用户无需 Python、Docker 或命令行。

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

- 10 信号 AI 高光检测（ASR + 直播聊天 + B站/抖音弹幕导入 + YouTube 热度图）与非连续片段拼接
- 词级本地转写与本地 VAD 校验时间线，每条剪辑附 virality 分数与推理依据
- 导出剪映草稿、FCPXML v1.10、CMX3600 EDL、离线 review.html 与平台发布包
- 12 工具 MCP server 支持 Claude Code/Claude Desktop/Cursor 等 agent 本地调用

## 适用场景

- 把直播回放和播客批量切成可发布的竖屏短视频
- 素材不出本机的前提下自动加字幕并转竖屏
- 通过 MCP 让 coding agent 自动完成切片流水线
- 导入平台数据回流指导下一轮高光筛选

## 场景标签

`语音识别` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L9: # HotClip — Free Open-Source AI Video Clipper: Long Videos → Viral Vertical Shorts
> L79: - **Your footage never leaves your machine**: Transcription, multimodal analysis, reframing, captions, compliance l
> L90: 2. **Pick highlights**: Local word-level transcription (or import existing SRT/WebVTT) + 10-signal multimodal evide

## 星数曲线

```mermaid
xychart-beta
    title "xixihhhh/hotclip 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 515 --> 629
    line [524, 526, 527, 531, 532, 542, 543, 546, 549, 554, 560, 567, 573, 574, 577, 579, 582, 585, 586, 595, 596, 598, 602, 607, 612, 615, 620]
```

2026-11-27 524 → 2026-12-26 620（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2d5f9af60b39` · [字段定义](../../DATASET.md)*
