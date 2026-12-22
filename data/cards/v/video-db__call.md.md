# video-db/call.md

⭐ 2,723 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/video-db/call.md) · [官网](https://docs.videodb.io/examples-and-tutorials/ai-copilots/call-md) · 组织维护

**会议录制与实时转录工具，接入 Claude/ChatGPT 查询**

桌面端会议录制应用：一键录制麦克风与系统音频（兼容 Zoom/Meet/Teams 等通话软件），提供实时转录、实时教练提示（如说话过多、独白过长时给出建议），通话结束后在 VideoDB 账户生成页面供分享与回看。关键机制是经由 VideoDB 的连接器或远程 MCP 服务器（mcp.videodb.io），让用户在 Claude、ChatGPT、Cursor 等应用中检索和追问已保存的会议录音与转录。依赖 VideoDB 账户，新账户附带免费额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键录制麦克风与系统音频，无需机器人加入通话
- 实时转录与实时教练提示（可自然语言引导 AI 教练）
- 通过 VideoDB 连接器或远程 MCP 服务器在 Claude/ChatGPT/Cursor 中查询会议内容
- 支持 Claude Code 或 Codex 在应用内回答会议问题、生成摘要与读取日历

## 适用场景

- 录制线上会议并获取实时转录与教练提示
- 在 Claude/ChatGPT 中询问会议决策或起草后续跟进
- 与同事分享带转录和笔记的通话页面

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L12:  Record your meetings with one click. A live transcript and coaching during the call, a page for every call after i
> L64: Call.md saves finished videos in your VideoDB account. Connect VideoDB once, and you can find your meeting recordin

## 星数曲线

```mermaid
xychart-beta
    title "video-db/call.md 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 2467 --> 2746
    line [2490, 2647, 2676, 2683, 2691, 2695, 2699, 2701, 2704, 2708, 2707, 2710, 2713, 2715, 2713, 2715, 2716, 2718, 2722, 2723]
```

2026-11-23 2,490 → 2026-12-22 2,723（+233）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a718288834ce` · [字段定义](../../DATASET.md)*
