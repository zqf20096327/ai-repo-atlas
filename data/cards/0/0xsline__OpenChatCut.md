# 0xsline/OpenChatCut

⭐ 3,671 · TypeScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/0xsline/OpenChatCut) · [官网](https://openchatcut.com) · 个人维护 · 中文 README

**本地优先的对话式 AI 视频编辑器，Agent 直接写多轨时间线**

基于 Electron + React + Remotion 的开源（AGPL）桌面/Web 视频编辑器，自称 ChatCut 的开源替代：内置对话 Agent 与外部 MCP 客户端（Claude Code、Codex）共享同一套编辑工具，把自然语言指令转化为可检查、可撤销的真实轨道/片段/转场/字幕编辑，而非一次性生成不可变视频。支持词级转写驱动的剪辑、自动字幕、图像/视频/语音/音乐生成任务、WebGL 特效与 LUT、FCPXML 与硬件加速 H.264 导出，并可经 Upload-Post 发布至多个社交平台。项目与媒体默认留在本机，API key 服务端持有。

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

- 内置 Agent 与外部 MCP Agent 共享同一套时间线编辑工具
- 词级转写驱动的文本剪辑、停顿处理与联动字幕
- 多轨时间线、WebGL 特效/LUT、运动图形模板与关键帧
- 导出 MP4/音频/字幕/FCPXML，支持硬件加速与导出队列

## 适用场景

- 口播与访谈视频：转写后用文本删除口误、停顿并自动生成字幕
- 导入素材后让 Agent 完成粗剪、转场、配乐与节奏
- 短视频二次构图并批量生成标题、字幕、配音与包装
- 通过 MCP 让 Codex/Claude Code 自动检查和修改真实工程文件

## 场景标签

 · 领域:视频创作/桌面工具

## 证据(README 行号)

> L52: OpenChatCut is an **open-source ChatCut alternative**: a video editor that brings **conversational agents** and **p
> L64: - 🤖 **Agent-native**: the built-in agent and external MCP agents share the same editing tools.
> L99: Traditional editors excel at precise control. One-shot AI video generators excel at producing results quickly. Open

## 星数曲线

```mermaid
xychart-beta
    title "0xsline/OpenChatCut 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3153 --> 3706
    line [3199, 3227, 3243, 3255, 3272, 3290, 3331, 3351, 3373, 3389, 3409, 3427, 3456, 3473, 3485, 3500, 3513, 3533, 3561, 3583, 3592, 3602, 3607, 3633, 3646, 3660]
```

2026-11-19 3,199 → 2026-12-18 3,660（+461）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f04dfb00362e` · [字段定义](../../DATASET.md)*
