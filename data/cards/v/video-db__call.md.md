# video-db/call.md

⭐ 2,727 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/video-db/call.md) · [官网](https://docs.videodb.io/examples-and-tutorials/ai-copilots/call-md) · 组织维护

**会议录制与实时转录工具，会议内容接入 Claude/ChatGPT 查询**

Call.md 是 VideoDB 出品的桌面应用（Mac/Windows/Linux 安装包），一键录制麦克风与系统声音，无需会议机器人加入；提供实时转录、实时教练提示（话轮、提问频率等），结束后在用户的 VideoDB 账户生成可分享的通话页面。通过 VideoDB 的连接器与远程 MCP 服务器，用户可在 Claude、ChatGPT、Cursor 等应用中查询会议记录；摘要可由 VideoDB 生成或交给 Claude Code/Codex。需登录 VideoDB 账户，新账户含免费额度。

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

- 一键录制麦克风与系统声音，无机器人加入通话
- 实时转录与可自然语言引导的实时 AI 教练
- 录制存入 VideoDB 账户，经 MCP 地址在 Claude/ChatGPT/Cursor 中检索会议内容
- 支持选择 Claude Code 或 Codex 做应用内回答与通话摘要

## 适用场景

- 在 Zoom/Meet/Teams 通话中边录边看转录、获得发言提示
- 会后让 Claude 或 ChatGPT 查找某通电话的结论并起草跟进
- 生成可分享的通话页面供他人观看录音与笔记

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12:  Record your meetings with one click. A live transcript and coaching during the call, a page for every call after i
> L42: - **Records with one click.** Floating controls at the bottom of your screen, or a keyboard shortcut. It records yo
> L48: - **Your meetings in Claude and ChatGPT.** Connect VideoDB to ask about calls saved in your account.

## 星数曲线

```mermaid
xychart-beta
    title "video-db/call.md 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2640 --> 2733
    line [2647, 2676, 2683, 2691, 2695, 2699, 2701, 2704, 2708, 2707, 2710, 2713, 2715, 2713, 2715, 2716, 2718, 2722, 2723, 2724, 2726]
```

2026-11-25 2,647 → 2026-12-24 2,726（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f9419e203724` · [字段定义](../../DATASET.md)*
