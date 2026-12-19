# 0xsline/OpenChatCut

⭐ 3,680 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/0xsline/OpenChatCut) · [官网](https://openchatcut.com) · 个人维护 · 中文 README

**对话式 AI 视频编辑器：agent 读写真实多轨时间线项目**

基于 Electron/Remotion 的本地优先视频编辑器，内置多轨时间线与对话 agent，二者共用同一套编辑工具；编辑结果写入真实轨道、片段、转场与字幕，可手动继续修改、撤销或交给外部 agent。支持词级转录驱动的文本剪辑、WebGL 特效/LUT、Motion Graphics 模板、AI 图像/视频/语音/音乐生成任务，导出 MP4、FCPXML 与完整项目数据。通过 Streamable HTTP MCP 供 Codex、Claude Code 等外部客户端读写项目。提供桌面安装包、npm 源码运行与 Docker 三种方式，AGPL 开源，另有 Pro 桌面版（7 天试用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 agent 与外部 MCP agent 共享同一套编辑工具，编辑以提案形式写入时间线
- 词级转录驱动的文本剪辑：删词、停顿处理、说话人识别、联动字幕
- 多轨时间线与 WebGL 特效、LUT、关键帧、Motion Graphics 模板
- 导出 MP4/音频/字幕/FCFPXML/完整项目，支持硬件加速与导出队列

## 适用场景

- 口播与访谈视频：转录后用文本删错词、停顿并自动生成字幕
- 让 agent 完成粗剪、转场、配乐，再手动精修时间线
- 通过 MCP 让 Codex/Claude Code 自动化处理真实项目
- 短视频多格式分发：改画幅、生成标题字幕配音并发布到社交平台

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L52: OpenChatCut is an **open-source ChatCut alternative**: a video editor that brings **conversational agents** and **p
> L64: - 🤖 **Agent-native**: the built-in agent and external MCP agents share the same editing tools.
> L124: |Timeline|Multitrack editing, move, trim, split, ripple edits, snapping, keyframes, markers, undo, and redo|

## 星数曲线

```mermaid
xychart-beta
    title "0xsline/OpenChatCut 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3183 --> 3715
    line [3227, 3243, 3255, 3272, 3290, 3331, 3351, 3373, 3389, 3409, 3427, 3456, 3473, 3485, 3500, 3513, 3533, 3561, 3583, 3592, 3602, 3607, 3633, 3646, 3660, 3671]
```

2026-11-20 3,227 → 2026-12-19 3,671（+444）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d494413f5520` · [字段定义](../../DATASET.md)*
