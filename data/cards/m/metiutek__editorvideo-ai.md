# metiutek/editorvideo-ai

⭐ 50 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/metiutek/editorvideo-ai) · [官网](https://pypi.org/project/vedit-mcp/) · 个人维护

**让 AI 通过对话操作时间线的本地非线性视频编辑器**

一个本地运行的非线性视频编辑器（时间线、轨道、剪切、转场），所有鼠标可执行的操作都以 MCP 工具形式暴露给 AI agent（83/130 个工具），AI 修改的与按钮调用的是同一套操作，结果实时显示在时间线上并可 Ctrl+Z 撤销。基于确定性 ffmpeg 渲染引擎，项目文件为 JSON 可版本控制。通过 uv/pipx 安装，界面在浏览器打开；支持 Claude Code、Cursor、Codex 等客户端接入，配音支持系统语音及 OpenAI/ElevenLabs/Piper。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 83/130 个 MCP 工具与 UI 按钮调用同一套操作，AI 与人工编辑无差别
- preview_frame/preview_grid 返回真实渲染帧，agent 可自查编辑结果
- music_beats 提供 BPM 与节拍偏移，剪辑可落在音乐节拍上
- 项目为 JSON 文档，可生成、diff 与版本控制

## 适用场景

- 口播/教程/游戏视频去静音、卡点剪切等重复性剪辑
- 已有 Claude Code/Cursor/Codex 的用户让编码 agent 兼职剪视频
- 开发者在脚本或流水线中通过 JSON 项目文件做视频剪辑
- 本地处理素材，不上传、无水印导出并发布到 YouTube/TikTok

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  A normal video editor — timeline, clips, cuts, transitions — except an AI can use it for you.
> L93: The difference is that **everything you can do with the mouse, an AI can also do on command** —
> L134: |**An agent can actually edit**|130 MCP tools that are the *same* operations as the buttons: cut, split, speed, ke

## 星数曲线

```mermaid
xychart-beta
    title "metiutek/editorvideo-ai 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 23 --> 52
    line [25, 29, 39, 40, 41, 43, 44, 45, 46, 47, 48, 49, 50, 50]
```

2026-11-24 25 → 2026-12-23 50（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `6a7ea8cc96a2` · [字段定义](../../DATASET.md)*
