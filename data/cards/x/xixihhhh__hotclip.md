# xixihhhh/hotclip

⭐ 615 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/xixihhhh/hotclip) · [官网](https://xixihhhh.github.io/hotclip/) · 个人维护 · 中文 README

**本地运行的 AI 切片工具：长视频/直播回放一键切竖屏短视频**

HotClip 是一个 AGPL-3.0 开源的桌面 AI 剪辑应用（Electron，Win/macOS/Linux），把长视频、直播回放、播客切成 9:16 竖屏短片。核心机制：本地词级 ASR（SenseVoice/Paraformer/FireRedASR2/Whisper，可选 BYOK 云端）+ 10 信号多模态证据（弹幕/直播聊天、YouTube 热力图、响度、镜头检测、VLM、OCR 等）选高光，附传播分与理由；支持 12 种动效字幕模板、横转竖重构图、 Jianying/CapCut 草稿与 FCPXML/EDL 导出，全程本地处理不上传。另提供 12 工具 MCP server 供 agent 调用。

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

- 10 信号多模态高光检测，含直播聊天/弹幕热度加权
- 三档本地离线 ASR（SenseVoice/Paraformer/FireRedASR2 等，100% 离线）
- 12 工具零克隆 MCP server + Claude Code 插件/技能清单
- 导出剪映/CapCut 草稿、FCPXML v1.10、CMX3600 EDL 与 review.html

## 适用场景

- 把播客和直播回放批量切成竖屏短视频直接分发
- 素材敏感、要求全本地处理不云上传的剪辑工作流
- 让 Claude Code/Cursor 等 agent 通过 MCP 自动批量出片
- 导出时间线到 DaVinci/FCP/Premiere 做精修

## 场景标签

`语音识别` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: # HotClip — Free Open-Source AI Video Clipper: Long Videos → Viral Vertical Shorts
> L48: - **Your footage never leaves your machine**: Transcription, multimodal analysis, reframing, captions, compliance l
> L93: Use HotClip's **12-tool local MCP server** directly from Claude Code, Claude Desktop, Cursor, or any MCP-compatible

## 星数曲线

```mermaid
xychart-beta
    title "xixihhhh/hotclip 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 502 --> 622
    line [512, 517, 524, 526, 527, 531, 532, 542, 543, 546, 549, 554, 560, 567, 573, 574, 577, 579, 582, 585, 586, 595, 596, 598, 602, 607, 612]
```

2026-11-25 512 → 2026-12-24 612（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e12154a6c33f` · [字段定义](../../DATASET.md)*
