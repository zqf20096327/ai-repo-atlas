# video-db/call.md

⭐ 2,733 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/video-db/call.md) · [官网](https://docs.videodb.io/examples-and-tutorials/ai-copilots/call-md) · 组织维护

**一键录制会议并生成转录、笔记，接入 Claude/ChatGPT 查询**

VideoDB 出品的桌面应用（Mac/Windows/Linux 安装包）：一键录制麦克风与系统音频，无 bot 加入通话，支持 Zoom/Google Meet/Teams 等任意通话应用；提供实时转录、实时教练提示，通话结束后在 VideoDB 账户生成私有页面（录像、转录、笔记）。通过 VideoDB 的 MCP 连接器，Claude/ChatGPT/Cursor 可读取账户中的会议记录进行问答与后续处理；摘要可由 VideoDB 或 Claude Code/Codex 生成，依赖 VideoDB 账户与额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键录制麦克风与系统音频，无需 bot 加入通话
- 实时转录与可引导的 AI 教练提示
- 通过 VideoDB MCP 服务器（mcp.videodb.io）接入 Claude/ChatGPT/Cursor
- 支持屏幕/窗口录制（Mac/Windows），Linux 仅音频

## 适用场景

- 开会时录制并获得实时转录和表达建议
- 会后让 Claude 或 ChatGPT 检索通话内容、起草跟进
- 与同事共享通话页面并查看转录与笔记

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12:  Record your meetings with one click. A live transcript and coaching during the call, a page for every call after i
> L42: - **Records with one click.** Floating controls at the bottom of your screen, or a keyboard shortcut. It records yo
> L66: VideoDB is the common place between the two. Call.md writes each call into your VideoDB account. Claude and ChatGPT

## 星数曲线

```mermaid
xychart-beta
    title "video-db/call.md 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2698 --> 2736
    line [2701, 2704, 2708, 2707, 2710, 2713, 2715, 2713, 2715, 2716, 2718, 2722, 2723, 2724, 2726, 2727, 2728, 2729, 2730, 2731, 2733]
```

2026-12-02 2,701 → 2026-12-31 2,733（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `aaf13200b8db` · [字段定义](../../DATASET.md)*
