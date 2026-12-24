# metiutek/editorvideo-ai

⭐ 51 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/metiutek/editorvideo-ai) · [官网](https://pypi.org/project/vedit-mcp/) · 个人维护

**让 AI 按指令操作时间线的本地非线性视频编辑器**

vedit 是一个本地运行的视频编辑器，具备时间线、轨道、剪切、变速、调色、转场等常规非线性编辑功能；其特点是鼠标可做的操作与 AI 可调用的操作是同一套接口（130 个 MCP 工具），agent 通过 preview_frame/preview_grid 查看真实渲染帧、按 music_beats 的 BPM 数据卡点剪切。项目文件为 JSON 文档，可脚本化生成与版本管理。渲染由确定性 ffmpeg 引擎完成，本地运行、无订阅与上传。通过 uv 安装 PyPI 包，可选接入 Claude Code/Cursor/Codex 作为操控 agent；语音转写、主体检测、HTML 片段等为可选 extras。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 130 个 MCP 工具与 UI 按钮调用相同操作，AI 编辑与手动编辑共享同一状态并可 Ctrl+Z 撤销
- preview_frame/preview_grid 返回真实渲染帧，music_beats 提供 BPM 与节拍偏移用于卡点
- 项目即 JSON 文档，支持脚本生成、diff 与版本控制
- 本地确定性 ffmpeg 渲染，GPU（NVIDIA/Intel/AMD）可选自动启用

## 适用场景

- 剪口播/教程/游戏视频时让 AI 完成去停顿、卡点、加字幕等重复操作
- 已用 Claude Code/Cursor/Codex 的开发者一行配置接入视频编辑能力
- 把视频项目作为 JSON 纳入脚本或流水线自动化处理
- 本地离线剪辑，无需上传素材或订阅服务

## 场景标签

 · 领域:多媒体/视频工具

## 证据(README 行号)

> L90: vedit is a video editor. The ordinary kind: a timeline, video and audio tracks, clips you
> L93: The difference is that **everything you can do with the mouse, an AI can also do on command** —
> L134: |**An agent can actually edit**|130 MCP tools that are the *same* operations as the buttons: cut, split, speed, ke

## 星数曲线

```mermaid
xychart-beta
    title "metiutek/editorvideo-ai 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 23 --> 52
    line [25, 29, 39, 40, 41, 43, 44, 45, 46, 47, 48, 49, 50, 50]
```

2026-11-25 25 → 2026-12-24 50（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `35ac63b10321` · [字段定义](../../DATASET.md)*
