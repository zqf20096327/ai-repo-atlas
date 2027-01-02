# video-db/call.md

⭐ 2,744 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/video-db/call.md) · [官网](https://docs.videodb.io/examples-and-tutorials/ai-copilots/call-md) · 组织维护

**一键录制会议并生成转录，接入 Claude/ChatGPT 追问**

Call.md 是 VideoDB 出品的桌面会议录制应用（Mac/Windows/Linux 安装包），支持一键录制麦克风与系统音频、屏幕录制、实时转录与实时说话建议，无需机器人入会，兼容 Zoom/Google Meet/Teams 等通话应用。录制结束生成 VideoDB 页面供分享。通过 VideoDB 账号与 MCP 服务器，将会议录音接入 Claude、ChatGPT、Cursor 等 AI 应用中检索与追问；依赖 VideoDB 云账号存储。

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

- 一键录制系统音频与麦克风，无需机器人加入通话
- 实时转录与实时说话提示，含可用自然语言引导的 AI 教练
- 通过 VideoDB 连接器与远程 MCP 服务器在 Claude/ChatGPT 中检索会议内容
- 支持 Claude Code 或 Codex 在应用内回答与生成会议摘要

## 适用场景

- 录制线上会议并自动生成转录与笔记页面
- 会中收到说话过长、提问过少的实时提示
- 会后向 AI 助手查询某次会议达成的决定
- 把会议录像与转录分享给团队成员查看

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L42: - **Records with one click.** Floating controls at the bottom of your screen, or a keyboard shortcut. It records yo
> L46: - **Live coaching.** Short tips when you talk too much, run a long monologue or ask few questions, plus an AI coach
> L64: Call.md saves finished videos in your VideoDB account. Connect VideoDB once, and you can find your meeting recordin

## 星数曲线

```mermaid
xychart-beta
    title "video-db/call.md 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2700 --> 2748
    line [2704, 2708, 2707, 2710, 2713, 2715, 2713, 2715, 2716, 2718, 2722, 2723, 2724, 2726, 2727, 2728, 2729, 2730, 2731, 2733, 2744, 2744]
```

2026-12-04 2,704 → 2027-01-02 2,744（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bd1755c2ea45` · [字段定义](../../DATASET.md)*
