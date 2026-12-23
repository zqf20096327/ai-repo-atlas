# heygen-com/hyperframes

⭐ 112,084 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/heygen-com/hyperframes) · [官网](https://hyperframes.studio) · 组织维护

**面向个人与 AI agent 的开源视频编辑框架，HTML 渲染 MP4**

HeyGen 开源的 HTML/CSS/JS 转确定性 MP4 视频框架（Apache 2.0），提供四种使用路径：浏览器版 Studio、桌面 Studio 应用（内置 agent）、CLI 手动操作，或通过 skills 接入 Claude Code/Codex/Cursor 等编码 agent。附 10 个 skills、约 450 个可编辑组件目录，支持本地渲染、云渲染与 AWS Lambda。需 Node.js 22.19+ 与 FFmpeg；Studio 有免费额度与 Pro 订阅（$25/月，含额外模型）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,101 位贡献者
- 涨星:近 1 天 **+994**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:LINUX · 协议:MCP

## 能力要点

- HTML/CSS/JS 与可寻址动画渲染为确定性 MP4
- 10 个 skills 教 agent 完成规划、写 HTML、预览、渲染的完整循环
- 约 450 个即装即用组件：转场、字幕、图表、地图、3D 等
- 支持本地 CLI 渲染、hyperframes cloud render 与 AWS Lambda

## 适用场景

- 用手机素材生成带字幕与音乐的 TikTok/Instagram 短视频
- 让编码 agent 根据文档、PR 或链接生成产品演示视频
- 把任意现有视频重建为可逐帧编辑的 HyperFrames 项目
- 用代码生成可复用于自动化内容管线的动态图形

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L30: Underneath, HyperFrames is a free, open-source framework (Apache 2.0) for turning HTML, CSS, JavaScript, media and 
> L38: |**Your coding agent or the CLI**|Claude Code, Codex, Cursor, Gemini CLI and other agents, or the `hyperframes` CLI
> L109: Requirements: Node.js 22.19+ and FFmpeg. Render in the cloud with `hyperframes cloud render`, or on your own AWS L

## 星数曲线

```mermaid
xychart-beta
    title "heygen-com/hyperframes 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 85832 --> 114470
    line [88218, 88955, 90116, 90804, 91479, 92021, 92628, 93489, 94439, 95204, 95829, 96209, 96651, 97144, 98046, 98473, 98830, 100136, 102196, 105620, 107265, 109539, 110031, 110492, 110908, 111533, 112084]
```

2026-11-24 88,218 → 2026-12-23 112,084（+23,866）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a1a30103a0da` · [字段定义](../../DATASET.md)*
