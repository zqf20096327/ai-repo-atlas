# video-db/call.md

⭐ 2,718 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/video-db/call.md) · [官网](https://docs.videodb.io/examples-and-tutorials/ai-copilots/call-md) · 组织维护

**给开会者一键录制并转录会议，并接入 Claude/ChatGPT 分析**

Call.md 是一款桌面应用：一键录制会议麦克风与系统声音（无需机器人加入），提供实时转录、发言行为提示与可用自然语言引导的 AI 教练；停止录制后生成公开的 VideoDB 页面，包含录音、转录与笔记。录像保存在用户的 VideoDB 账户，可通过 VideoDB 连接器在 Claude、ChatGPT、Cursor 等 MCP 应用中查询会议内容。提供 macOS（Apple silicon/Intel）、Windows、Linux 安装包，从 2.0.5 起支持自动更新；Stop 后默认发布公开页面，且默认向 Amplitude 共享使用数据（可关闭）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键录制系统音频与麦克风，兼容 Zoom/Google Meet/Teams 等任意通话应用
- 实时转录与可引导的 AI 教练提示
- 录像存入 VideoDB 账户，经 MCP 服务器 mcp.videodb.io 供 Claude/ChatGPT/Cursor 查询
- 支持 Mac/Windows 录屏（可选显示器或窗口），Linux 仅录音

## 适用场景

- 会议中获取实时转录与发言节奏提示
- 会后让 Claude 或 ChatGPT 查询通话中的决策与要点
- 通过公开页面与团队分享会议录音与笔记

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12:  Record your meetings with one click. A live transcript and coaching during the call, a page for every call after i
> L39: - **Records with one click.** Floating controls at the bottom of your screen, or a keyboard shortcut. It records yo
> L43: - **Live coaching.** Short tips when you talk too much, run a long monologue or ask few questions, plus an AI coach

## 星数曲线

```mermaid
xychart-beta
    title "video-db/call.md 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2036 --> 2780
    line [2098, 2100, 2101, 2257, 2490, 2647, 2676, 2683, 2691, 2695, 2699, 2701, 2704, 2708, 2707, 2710, 2713, 2715, 2713, 2715, 2716, 2718]
```

2026-11-17 2,098 → 2026-12-16 2,718（+620）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ab34b2d9d928` · [字段定义](../../DATASET.md)*
