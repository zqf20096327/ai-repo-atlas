# MrFadiAi/kino-seedance-studio

⭐ 14 · TypeScript · MIT · 推送 2026-08-24 · [GitHub](https://github.com/MrFadiAi/kino-seedance-studio) · 个人维护

**自托管 AI 电影工作室：导演 Agent 生成视频并剪辑导出**

自托管的 Next.js 单用户应用，包含两个标签页：Studio 标签中一个运行在电影制作知识库（Seedance 提示词方法论、镜头语法、故障修正）上的导演 Agent，负责规划镜头、撰写提示词并触发生成；Editor 标签提供时间线剪辑器，支持裁剪、11 种转场、字幕烧录、配音混音，通过 ffmpeg 渲染导出 MP4。视频生成依赖 Seedance 2.5，经由 Atlas Cloud MCP 官方服务器或 MuAPI 接入。状态存储于浏览器 localStorage，README 声明设计为单用户，公开部署前需自行添加认证。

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

- 导演 Agent 提供 render_edit、inspect_take（帧采样视觉 QA）、reshoot_matching 等 Agent 工具
- CapCut 风格时间线剪辑器，ffmpeg 渲染管线：trim → xfade → drawtext → 音频混音
- Auto-QA 模式自动视觉检查每个完成的镜头并提议修正性重拍（不自动触发）
- 4 个内嵌技能模板：Space Walkthrough、Product Spot、Food Reel、Character Intro

## 适用场景

- 从自己的照片批量生成电影感视频片段
- 用 Agent 自动生成、质检并组装成片
- 在时间线上剪辑、加字幕配音并导出 MP4

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **An open-source, all-in-one AI film studio.** Brief a director agent in chat, generate cinematic video from your ph
> L10: - **Studio tab — an AI director, not a chatbot.** GLM-5.3 (or any Anthropic-compatible model) runs on a filmmaker k
> L11: - **Editor tab — a real timeline.** Drop finished takes on the video track, drag clip edges to trim, pick from 11 t

## 星数曲线

```mermaid
xychart-beta
    title "MrFadiAi/kino-seedance-studio 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-20"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-03 13 → 2026-12-20 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ab620bb65e49` · [字段定义](../../DATASET.md)*
