# video-db/call.md

⭐ 2,724 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/video-db/call.md) · [官网](https://docs.videodb.io/examples-and-tutorials/ai-copilots/call-md) · 组织维护

**会议录制与实时转录工具：录制会议并接入 Claude/ChatGPT 查询**

Call.md 是 VideoDB 出品的桌面应用，一键录制麦克风与系统声音，兼容 Zoom、Google Meet、Teams 等通话软件，无 bot 加入会议；提供实时转录、直播发言提示（talk too much、长独白等）与可用自然语言引导的 AI coach。录制结束后在 VideoDB 账户生成私人页面，含录音、转录与笔记，可按邮箱或链接分享。会议数据通过 VideoDB 的 connector/MCP 服务器接入 Claude、ChatGPT、Cursor 等应用查询，也可在应用内用 Claude Code 或 Codex 回答。依赖 VideoDB 账户，新账户附赠免费额度，摘要与转录消耗额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键录制麦克风与系统声音，无 bot 加入，支持屏幕/窗口录制（Mac/Windows）
- 实时转录与 live coaching 提示及可自然语言引导的 AI coach
- 录制结束生成 VideoDB 私人页面，可分享转录、笔记与录音
- 通过 VideoDB connector 与远程 MCP 服务器（mcp.videodb.io）接入 Claude、ChatGPT、Cursor

## 适用场景

- 录制线上会议并获取实时转录与发言提示
- 会后把会议录音、笔记交给 Claude/ChatGPT 查询决策与起草跟进
- 按邮箱或链接与团队成员共享会议页面
- 通过日历提醒在 Calls 页直接加入并录制下一场会议

## 场景标签

`语音识别` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L12:  Record your meetings with one click. A live transcript and coaching during the call, a page for every call after i
> L45: - **Live transcript.** The latest lines appear above the controls. The transcript stays visible when the bar shrink
> L48: - **Your meetings in Claude and ChatGPT.** Connect VideoDB to ask about calls saved in your account.

## 星数曲线

```mermaid
xychart-beta
    title "video-db/call.md 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2467 --> 2747
    line [2490, 2647, 2676, 2683, 2691, 2695, 2699, 2701, 2704, 2708, 2707, 2710, 2713, 2715, 2713, 2715, 2716, 2718, 2722, 2723, 2724]
```

2026-11-24 2,490 → 2026-12-23 2,724（+234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a0c210b10470` · [字段定义](../../DATASET.md)*
