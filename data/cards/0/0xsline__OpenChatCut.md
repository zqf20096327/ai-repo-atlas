# 0xsline/OpenChatCut

⭐ 3,646 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/0xsline/OpenChatCut) · [官网](https://openchatcut.com) · 个人维护 · 中文 README

**本地优先的对话式 AI 视频编辑器，Agent 写入真实多轨时间线**

开源（AGPL）的桌面/网页视频编辑器，将对话式 Agent 与专业多轨时间线放进同一工作区：Agent 与外部 MCP 客户端（如 Claude Code、Codex）共享同一套编辑工具，每次编辑写入真实轨道、片段、转场、字幕与特效，可手动继续修改、撤销或交接给其他 Agent。支持词级转录驱动的文本剪辑、WebGL 特效、LUT、Motion Graphics、AI 生成任务（图像/视频/语音/音乐/音效）与 MP4/FCPXML 导出。项目与媒体默认留在本地，API key 存于服务端；未配置凭据时本地剪辑等功能仍可用。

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

- 内置 Agent 与外部 MCP Agent 共享同一套编辑工具，编辑可撤销、可交接
- 词级转录驱动的文本剪辑、停顿处理、说话人与联动字幕
- 导出 MP4、音频、字幕、FCPXML 与完整项目数据，支持硬件加速 H.264
- Agent 可经 Upload-Post 发布成片至 TikTok、YouTube 等平台，发布前需确认

## 适用场景

- 口播/访谈视频转录后用文本删错词、停顿并自动生成字幕
- 导入素材后让 Agent 完成粗剪、转场与配乐
- 通过 MCP 让 Claude Code 或 Codex 检查并修改真实视频工程
- 用模板或 Agent 生成可编辑的 Motion Graphics 片段

## 场景标签

`图像视频处理` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L52: OpenChatCut is an **open-source ChatCut alternative**: a video editor that brings **conversational agents** and **p
> L64: - 🤖 **Agent-native**: the built-in agent and external MCP agents share the same editing tools.
> L203: Only add the model or media-service credentials you actually use to `.env.local`. Features without configured thir

## 星数曲线

```mermaid
xychart-beta
    title "0xsline/OpenChatCut 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3103 --> 3681
    line [3151, 3176, 3199, 3227, 3243, 3255, 3272, 3290, 3331, 3351, 3373, 3389, 3409, 3427, 3456, 3473, 3485, 3500, 3513, 3533, 3561, 3583, 3592, 3602, 3607, 3633]
```

2026-11-17 3,151 → 2026-12-16 3,633（+482）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e7cd8edae07a` · [字段定义](../../DATASET.md)*
