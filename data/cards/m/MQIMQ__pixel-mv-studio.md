# MQIMQ/pixel-mv-studio

⭐ 3 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/MQIMQ/pixel-mv-studio) · 个人维护 · 中文 README

**让 AI 编程工具用代码把歌曲/视频逐帧绘制成像素风 MV**

以 SKILL.md 形式分发的 Agent Skill：AI 编程工具读取流程后，自动安装环境、提取歌词（本地文本/LRC/内嵌标签/LRCLIB/本地 Whisper 四级降级）、分析歌曲含义并设计分镜，再用 Node.js + Skia 在低分辨率画布逐帧绘制像素动画，经 FFmpeg 编码输出带声音的 MP4 与 3:4 封面；不使用视频生成模型，默认本机处理音视频。支持 4:3/16:9/9:16，也提供不依赖 AI 的命令行脚本路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐帧代码绘制像素动画，FFmpeg 编码，不经视频生成模型
- 四级歌词提取（文本/LRC/SRT、内嵌标签、LRCLIB、本地 Whisper）带匹配率闸门
- 支持 DeepSeek Harness、Claude Code、Codex、Gemini CLI 等读取 SKILL.md 的工具
- 提供脱离 AI 的 Node 命令行脚本路径与安装自检脚本 doctor.mjs

## 适用场景

- 把喜欢的歌曲做成带歌词分镜的 Q 版像素 MV
- 从视频片段生成像素风短视频与 3:4 封面
- 新手不想写代码，由 AI 编程工具自动完成环境安装与制作
- 开发者直接用命令行脚本定制分镜与角色 API

## 场景标签

`编码 Agent` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L14: 给 AI 编程工具一段歌或一条视频，它会自己装环境、查歌词、读懂这首歌、设计分镜、逐帧画像素动画，最后交给你一条**带声音的 MP4** 和一张 **3:4 封面**。
> L16: > **English:** An open-source Agent Skill that lets coding agents (DeepSeek Harness + DeepSeek-V4.1-Flash, Claude C
> L112: 工作原理：Node.js + `@napi-rs/canvas`（Skia）在低分辨率原生画布上逐帧绘制 → 整数倍放大 → 裸帧直接送进 FFmpeg。不启动浏览器，也不生成中间图片。

## 星数曲线

```mermaid
xychart-beta
    title "MQIMQ/pixel-mv-studio 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `6955d6ee0cdc` · [字段定义](../../DATASET.md)*
