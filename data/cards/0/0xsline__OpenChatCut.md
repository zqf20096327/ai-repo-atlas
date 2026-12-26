# 0xsline/OpenChatCut

⭐ 3,804 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/0xsline/OpenChatCut) · [官网](https://openchatcut.com) · 个人维护 · 中文 README

**本地优先的对话式 AI 视频编辑器：Agent 写入多轨时间线**

开源（AGPL）的本地优先视频编辑器，将对话 Agent 与专业多轨时间线编辑放在同一工作区：Agent 读取项目、生成可审阅的剪辑提案，写入真实的轨道、片段、转场、字幕与效果，可继续手动编辑、撤销或交由其他 Agent 处理。支持词级转录驱动的剪辑、WebGL 特效、LUT、Motion Graphics、图像/视频/语音/音乐生成任务，以及 MP4/音频/SRT/FCFPXML 导出。内置 Agent 与通过 MCP 接入的 Codex、Claude Code 等外部客户端共享同一套编辑工具。项目与媒体默认留在本地，API 密钥留在服务端；提供 macOS/Windows/Linux 安装包、源码运行与 Docker 方式。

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

- 内置 Agent 与外部 MCP Agent 共享同一套编辑工具，剪辑以提案形式写入真实时间线
- 词级转录驱动剪辑：文本删减、停顿处理、说话人识别与联动字幕
- 多轨时间线、WebGL 特效、LUT、Motion Graphics 模板与关键帧
- 导出 MP4、音频、字幕、FCPXML 与完整项目数据，支持硬件加速 H.264

## 适用场景

- 口播/访谈视频转写后用文本删除口误与停顿并自动生成字幕
- 导入素材后让 Agent 生成粗剪、转场与配乐
- 通过 MCP 让 Codex/Claude Code 检查和修改真实视频项目
- 批量生成短视频的标题、字幕、配音与画面包装

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L52: OpenChatCut is an **open-source ChatCut alternative**: a video editor that brings **conversational agents** and **p
> L64: - 🤖 **Agent-native**: the built-in agent and external MCP agents share the same editing tools.
> L71: - 🖥️ **Local-first**: projects and media stay on your machine by default, while API keys remain server-side.

## 星数曲线

```mermaid
xychart-beta
    title "0xsline/OpenChatCut 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3306 --> 3849
    line [3351, 3373, 3389, 3409, 3427, 3456, 3473, 3485, 3500, 3513, 3533, 3561, 3583, 3592, 3602, 3607, 3633, 3646, 3660, 3671, 3680, 3694, 3721, 3733, 3752, 3768, 3804]
```

2026-11-27 3,351 → 2026-12-26 3,804（+453）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c092696e57b9` · [字段定义](../../DATASET.md)*
