# makur6371/Vectrail

⭐ 10 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/makur6371/Vectrail) · [官网](https://makur.top/vectrail/) · 个人维护 · 中文 README

**给 Windows 创作者的开源本地 AI 视频编辑器，支持 agent 自动剪辑**

MIT 许可的 Windows 10/11 本地视频编辑器，Electron + React + WebGL2 实现。核心是多轨时间线、实时调色、FFmpeg 导出与本地 Whisper 转录；通过 88 个工具的本地 MCP 服务器（HTTP + stdio）接入 Codex、Claude Code、Claude Desktop 等 agent 执行自动剪辑，AI 编辑结果保留在时间线上可人工修改。需 PATH 中有 FFmpeg/FFprobe；云端 AI 为可选配置，可能产生订阅费用。自称受 Editroom 启发的独立 Windows 替代品，非官方 Editroom。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 服务器暴露 88 个工具供 Codex/Claude Code 等 agent 自动剪辑
- Whisper 本地转录与口头词/静音清理、多机位切换自动剪辑
- Code Motion 引擎将 HTML/SVG/Three.js 图形按 BPM 同步渲染为透明 WebM/MP4 叠层
- 支持导出剪映/CapCut 草稿与 .fcpxml

## 适用场景

- 让 Claude Code/Codex agent 检查素材并自动完成切割与调色
- 口播视频自动生成时间字幕并清理口头词
- 做 Three.js/HTML 动效叠层并随音频节拍渲染
- 把项目导出为剪映/CapCut 草稿继续编辑

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Open-source AI video editor for Windows | Editroom-inspired | MCP, Codex & Claude Code.**
> L24: Vectrail is a free, MIT-licensed, locally running AI-native video editor for Windows 10/11 x64. It is an independen
> L32: 1. **AI Agent Editing via MCP (88 Tools)**: Connect **Codex**, **Claude Code**, **Claude Desktop**, or any MCP agen

## 星数曲线

```mermaid
xychart-beta
    title "makur6371/Vectrail 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 4 --> 11
    line [5, 7, 9, 10, 10]
```

2026-12-23 5 → 2026-12-30 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4dd196850098` · [字段定义](../../DATASET.md)*
