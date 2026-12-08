# metiutek/editorvideo-ai

⭐ 45 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/metiutek/editorvideo-ai) · [官网](https://pypi.org/project/vedit-mcp/) · 个人维护 · 中文 README

**让 AI 通过 MCP 操控的非线性视频编辑器**

一个常规形态的视频编辑器：时间线、视频/音轨、剪辑、转场、调色，项目以 JSON 文档存储可版本化。特点是按钮与 AI 调用同一套操作——提供 130 个 MCP 工具（剪、切、变速、关键帧、特效、渲染），agent 可通过 preview_frame/preview_grid 看到真实渲染帧自查，配合 Claude Code、Cursor、Codex 使用。基于 ffmpeg 确定性渲染，本地运行，带浏览器 Web 界面与 CLI，支持语音配音、字幕、封面生成与 YouTube/TikTok 发布。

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

- 130 个 MCP 工具与 UI 按钮调用同一套操作，agent 可完整操控时间线
- preview_frame/preview_grid 返回真实渲染帧，agent 可视自查
- music_beats 提供 BPM/节拍数据实现卡点剪辑，plan_edit 分镜评分选条
- 浏览器 Web UI 与 CLI 并存，Ctrl+Z 可撤销 agent 的任何操作

## 适用场景

- 口播/教程/游戏视频去空白、卡点、加字幕的批量粗剪
- 让 Claude Code 等 coding agent 以脚本方式剪辑视频
- JSON 项目文件纳入 git 做流水线化视频处理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L79: vedit is a video editor. The ordinary kind: a timeline, video and audio tracks, clips you
> L82: The difference is that **everything you can do with the mouse, an AI can also do on command** —
> L123: |**An agent can actually edit**|130 MCP tools that are the *same* operations as the buttons: cut, split, speed, ke

## 星数曲线

```mermaid
xychart-beta
    title "metiutek/editorvideo-ai 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 17 --> 46
    line [19, 20, 21, 22, 25, 29, 39, 40, 41, 43, 44, 44]
```

2026-11-08 19 → 2026-12-08 44（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `2618c74da25c` · [字段定义](../../DATASET.md)*
