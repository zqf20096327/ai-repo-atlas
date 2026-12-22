# metiutek/editorvideo-ai

⭐ 50 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/metiutek/editorvideo-ai) · [官网](https://pypi.org/project/vedit-mcp/) · 个人维护

**AI 可代替你操作的非线性视频编辑器，本地 ffmpeg 运行**

一个常规的非线性视频编辑器（时间线、轨道、剪切、转场、调色），特点是按钮与 AI 调用同一套操作：agent 通过 MCP 提供 130 个工具执行剪切、分割、变速、关键帧、渲染等。agent 可读取真实渲染帧与接触表预览自身工作，music_beats 返回 BPM 与节拍信息用于卡点剪辑，plan_edit 对长镜头分段打分选 take。项目以 JSON 文档保存，可 diff 与版本控制；渲染确定性，本地运行，MIT 许可，无上传与水印。语音旁白支持系统语音及 OpenAI、ElevenLabs、Piper 等可选后端。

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

- 130 个 MCP 工具与 UI 按钮调用同一套编辑操作
- preview_frame/preview_grid 返回真实渲染帧供 agent 自检
- music_beats 提供节拍数据、plan_edit 对镜头分段打分选 take
- 项目即 JSON 文档，可生成、diff 与版本控制

## 适用场景

- 口播/教程/游戏视频的剪辑：去静默、卡点、加字幕
- 让 Claude Code/Cursor/Codex 等编码 agent 顺带剪视频
- 在脚本或流水线中以 JSON 方式批量生成与渲染视频项目

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L90: vedit is a video editor. The ordinary kind: a timeline, video and audio tracks, clips you
> L93: The difference is that **everything you can do with the mouse, an AI can also do on command** —
> L94: because the buttons and the AI call the exact same operations. Nothing is AI-only, nothing

## 星数曲线

```mermaid
xychart-beta
    title "metiutek/editorvideo-ai 星数(近 14 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 23 --> 52
    line [25, 29, 39, 40, 41, 43, 44, 45, 46, 47, 48, 49, 50, 50]
```

2026-11-23 25 → 2026-12-22 50（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `822f20fbe1bf` · [字段定义](../../DATASET.md)*
