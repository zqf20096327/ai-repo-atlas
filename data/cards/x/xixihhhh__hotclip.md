# xixihhhh/hotclip

⭐ 560 · TypeScript · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/xixihhhh/hotclip) · [官网](https://xixihhhh.github.io/hotclip/) · 个人维护 · 中文 README

**给内容创作者的本地 AI 切片工具：长视频一键切竖屏短视频**

基于 Electron 的桌面应用，将长视频、直播回放和播客切为 9:16 竖屏短视频。核心机制：本地词级转写（SenseVoice/Paraformer/FireRedASR2 等三档 CPU 引擎，可选云端 BYOK）、9 信号多模态高光检测（ASR+弹幕热度+响度+镜头边界+表情+VLM+OCR+审阅反馈）、多段拼接、多机位说话人自动切换、动态词级字幕。全流程本地运行，无水印、无积分制。提供 Windows 安装包/便携版、macOS DMG、Linux AppImage，以及 headless CLI 和 10 工具 MCP 服务器供 agent 调用。许可证为 AGPL-3.0。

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

- 9 信号多模态高光检测（含弹幕/直播聊天热度加权与反刷屏上限）
- 三种本地 ASR 引擎可选，支持导入已有 SRT/WebVTT
- 一键导出竖屏片段、封面、发布文案及可编辑剪映/CapCut 草稿、CMX3600 EDL
- 10 工具零克隆 MCP 服务器，可通过 npx 注册到 Claude Code 等客户端

## 适用场景

- 把播客和直播回放批量切成竖屏短视频直接发布
- 在本地处理未公开素材，不上传云端
- 通过 MCP 让 coding agent 自动跑切片任务队列
- 导出剪映草稿或 EDL 在剪辑软件里继续精修

## 场景标签

`语音识别` `多模态` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: # HotClip — Free Open-Source AI Video Clipper: Long Videos → Viral Vertical Shorts
> L48: - **Your footage never leaves your machine**: Transcription, multimodal analysis, reframing, captions, compliance l
> L59: 2. **Pick highlights**: Local word-level transcription (or import existing SRT/WebVTT) + 9-signal multimodal eviden

## 星数曲线

```mermaid
xychart-beta
    title "xixihhhh/hotclip 星数(近 26 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 432 --> 571
    line [443, 449, 457, 459, 462, 464, 471, 475, 488, 495, 499, 503, 505, 512, 517, 524, 526, 527, 531, 532, 542, 543, 546, 549, 554, 560]
```

2026-11-10 443 → 2026-12-09 560（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `193d5b7e89b4` · [字段定义](../../DATASET.md)*
