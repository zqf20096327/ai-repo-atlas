# delexw/motion-graphics-agent

⭐ 147 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/delexw/motion-graphics-agent) · 个人维护 · 中文 README

**面向创作者的桌面式 AI 动态图形工作台：把创意生成为动画影片**

Kiteva 是一个本地优先的桌面式创意工作台，流程为「创意 → 简报 → 动态图形组合 → 预览 → 成片 → 审查交付」。主模型从 199 个动态图形风格目录提出多个方向，由独立评估器打分；成片支持 1080p/1440p、可选字幕与本地旁白（Kokoro/Pocket TTS），渲染后用 ffprobe 解码与布局检查并修复。通过 MCP 服务器供外部 agent 调用，提供 Electron 桌面入口，MIT 许可，界面支持中英文切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 199 个动态图形风格与 46 种动效模式的目录
- 成片渲染后经 ffprobe 解码与布局/对比度检查并自动修复
- 通过 MCP 服务器支持外部 agent 搜索创意、保存草稿并启动构建
- 可导出含渲染器源码、OpenTimelineIO 时间线与 SRT 字幕的可编辑项目 ZIP

## 适用场景

- 把一段创意描述直接生成为带旁白与字幕的短片
- 为产品演示或科普内容批量产出动态图形视频
- 让外部 AI agent 通过 MCP 调用视频生成流程

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L13:  A personal creative room where an idea turns into a short motion-graphics film.
> L100: on what technology could make each one. The pile got big. So I built an agent to put that collection
> L121: - **Motion Graphic combinations.** The main model reads summaries of all 140 Motion Graphics and

## 星数曲线

```mermaid
xychart-beta
    title "delexw/motion-graphics-agent 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 163
    line [6, 8, 80, 64, 68, 73, 79, 86, 87, 89, 95, 100, 103, 106, 112, 119, 122, 131, 133, 136, 138, 143, 144, 147, 149, 147]
```

2026-10-31 6 → 2026-12-04 147（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ed2fa69a3785` · [字段定义](../../DATASET.md)*
