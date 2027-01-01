# metiutek/editorvideo-ai

⭐ 52 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/metiutek/editorvideo-ai) · [官网](https://metiu.xyz/projects/vedit/) · 个人维护

**让 AI agent 通过 MCP 操作的本地非线性视频编辑器**

vedit 是一个带时间线的非线性视频编辑器，安装后通过 uv 运行并在浏览器打开界面。核心机制是把 UI 按钮与 AI 可调用的操作统一为同一套 148 个 MCP 工具（剪辑、分割、变速、关键帧、转场、渲染），agent 可通过 preview_frame/preview_grid 看到真实渲染帧后自我检查，渲染结果确定性可复现，编辑由本地 ffmpeg 引擎执行。助手面板支持 Claude Code、Codex 等客户端接入，项目以 JSON 文档表示，可用 git 管理与脚本化。语音转写、目标检测、网页下载等能力为可选 extras。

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

- 148 个 MCP 工具与 UI 按钮调用相同操作，AI 与鼠标操作无隔离
- preview_frame/preview_grid 返回真实渲染帧供 agent 自检
- music_beats 返回 BPM 与节拍信息，支持按音乐节拍剪辑
- 项目为 JSON 文档，可 diff、版本控制与脚本化

## 适用场景

- 口播、教程、游戏视频的去静默与节拍剪辑
- 把视频编辑接入脚本或 CI 流水线处理
- 配合 Claude Code/Cursor/Codex 用对话驱动剪辑

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  A normal video editor — timeline, clips, cuts, transitions — except an AI can use it for you.
> L93: The difference is that **everything you can do with the mouse, an AI can also do on command** —
> L94: because the buttons and the AI call the exact same operations. Nothing is AI-only, nothing

## 星数曲线

```mermaid
xychart-beta
    title "metiutek/editorvideo-ai 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-25", "2027-01-01"]
    y-axis "stars" 39 --> 53
    line [40, 41, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52]
```

2026-12-02 40 → 2027-01-01 52（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 low · 依据 README sha `c0dbcbabad26` · [字段定义](../../DATASET.md)*
