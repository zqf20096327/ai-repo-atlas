# heygen-com/hyperframes

⭐ 102,196 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/heygen-com/hyperframes) · [官网](https://hyperframes.studio) · 组织维护

**面向用户与 AI agent 的开源 HTML 视频编辑器，渲染 MP4**

HyperFrames 是 HeyGen 开源的 AI 视频编辑器：底层为 Apache 2.0 框架，将 HTML、CSS、JavaScript、媒体与可寻址动画确定性地渲染为 MP4。使用方式包括浏览器版与桌面版 Studio（内置编辑 agent，需免费 HeyGen 账号）、接入 Claude Code/Codex/Cursor 等编码 agent 的 skills、以及本地 CLI（npx init/preview/render）。提供 9 个 skills 与约 450 个目录组件；支持视频重制、字幕、图表动画等。依赖 Node.js 22.19+ 与 FFmpeg；云渲染与 AWS Lambda 渲染可选。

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

- HTML/CSS/JS 到确定性 MP4 的渲染框架（Apache 2.0，无需 React）
- 9 个 agent skills 教会编码 agent 完成规划、写 HTML、预览、渲染的生产流程
- 约 450 个可编辑源码形式的目录组件（转场、字幕、图表、地图、3D 等）
- CLI/云渲染/AWS Lambda 三种渲染途径及视频分享审阅系统

## 适用场景

- 用手机素材生成带字幕与音乐的 TikTok/Instagram 短视频
- 通过对话让编码 agent 生成产品介绍、教程或解释类视频
- 把已有视频重制为可逐帧编辑的项目（/reverse-any-video）
- 用代码替代 After Effects 做自动化流水线里的动态图形

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L11:  The open-source AI video editor: create, edit, remake.
> L30: Underneath, HyperFrames is a free, open-source framework (Apache 2.0) for turning HTML, CSS, JavaScript, media and 
> L109: Requirements: Node.js 22.19+ and FFmpeg. Render in the cloud with `hyperframes cloud render`, or on your own AWS L

## 星数曲线

```mermaid
xychart-beta
    title "heygen-com/hyperframes 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 83522 --> 103893
    line [85219, 85929, 86488, 86995, 87422, 87795, 88218, 88955, 90116, 90804, 91479, 92021, 92628, 93489, 94439, 95204, 95829, 96209, 96651, 97144, 98046, 98473, 98830, 100136, 102196]
```

2026-11-16 85,219 → 2026-12-15 102,196（+16,977）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7f6c1f13f31e` · [字段定义](../../DATASET.md)*
