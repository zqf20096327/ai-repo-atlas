# nexu-io/openmotion

⭐ 20,010 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/nexu-io/openmotion) · [官网](https://open-design.ai/motion/) · 组织维护 · 中文 README

**开源视频动效工作室：用 agent 把参考视频重做成品牌视频并导出 MP4**

OpenMotion 定位为 Claude Motion 与 CapCut 的开源替代，是一个全栈 agentic 视频工作室：上传参考视频或粘贴社媒链接，由用户自己的编码 agent 拆解镜头与转场、以 HTML/CSS/JS 重建场景、生成缺失素材，并可在 Studio 时间线中编辑、渲染为 MP4，导出面向 YouTube/Shorts/Reels/TikTok 等平台。采用 BYOA/BYOK 模式，支持 22 个本地 agent（Claude Code、Codex、Qwen Code 等）；定义 Motion.md Markdown 格式描述镜头顺序与时间；集成 GPT Image、Seedance、Suno、ElevenLabs 等媒体模型生成图像、视频、音乐与配音。桌面端提供 macOS/Windows 安装包，也可经 ChatGPT Marketplace、Skills CLI（npx）或从源码本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 HTML/CSS/JS 编写视频场景，同一项目在 Studio 编辑并渲染 MP4
- BYOA/BYOK：支持 22 个本地 agent，使用用户自己的 API key
- Motion.md Markdown 格式描述镜头顺序、时长与转场
- 集成图像、视频、音乐、TTS 媒体模型的生成能力

## 适用场景

- 把参考视频用自己品牌与文案重做成营销视频
- 为 YouTube Shorts、Reels、TikTok 制作竖版短视频
- 用 agent 批量修改口播、字幕、结尾等视频版本
- 导入 HyperFrames 项目 ZIP 继续编辑

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L26: OpenMotion is a **full-stack agentic video** studio and an **open-source alternative to Claude Motion and CapCut**.
> L28: - 🎬 **Full-stack video recreation.** Code video with HTML. Your agent breaks down the reference, rebuilds its shots
> L29: - 🔑 **BYOA — Bring Your Own Agent. BYOK — Bring Your Own Keys.** OpenMotion is free and open source. Recreate video

## 星数曲线

```mermaid
xychart-beta
    title "nexu-io/openmotion 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 9953 --> 20924
    line [10867, 11770, 12797, 13844, 14626, 15246, 15713, 16322, 16700, 16932, 17201, 17548, 17910, 18265, 18525, 18735, 18872, 18976, 19108, 19425, 19564, 19671, 19747, 19837, 19943, 20010]
```

2026-11-18 10,867 → 2026-12-17 20,010（+9,143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `83dbee7eb00a` · [字段定义](../../DATASET.md)*
