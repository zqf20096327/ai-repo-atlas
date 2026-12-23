# saeedkolivand/claude-usage-streamdeck-plugin

⭐ 23 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/saeedkolivand/claude-usage-streamdeck-plugin) · [官网](https://claude-usage.iamsaeed.dev/) · 个人维护

**给 Claude Code 用户的 Stream Deck 用量与成本监控插件**

Elgato Stream Deck 插件，在实体按键上显示 Claude 会话（5 小时）与每周（7 天）用量限额，以及从本地 Claude Code JSONL 转录文件统计的 token 与成本数据。每个键可配置一种指标，支持进度环、重置倒计时、燃烧速率预测与 7 天柱状图；适配 Stream Deck + 触控条与 Neo 信息条，并可接入 Claude Code 的权限/提问/完成提醒。每 60 秒轮询一次，点击按键可强制刷新，并把全部数据写入本机 stats.json 供 OBS 覆盖层与脚本读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个按键可配置一种用量指标，支持会话/每周/每模型窗口与轮播
- 从本地 Claude Code JSONL 转录统计 token 与成本，并持久化到 ~/.claude-usage/
- 适配 Stream Deck + 触控条与 Neo 信息条，并有 Claude Code 会话提醒动作
- 每 60 秒轮询，输出 stats.json 机器可读文件供 OBS 与脚本使用

## 适用场景

- 在 Stream Deck 按键上实时查看 Claude 会话与每周限额
- 追踪本地 Claude Code 会话的 token 消耗与成本
- 在 OBS 直播画面中叠加自己的 AI 用量数据
- 用硬件按键提醒接入 Claude Code 的权限请求与会话状态

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L3: Stream Deck keys that show your **live Claude usage limits** and your **local
> L22: |**Session (5h)**|Limit (live)|`oauth/usage` endpoint (same as Claude Code's `/usage`)|big % + ring gauge + reset c
> L68: **To run:** the official Elgato Stream Deck app

## 星数曲线

```mermaid
xychart-beta
    title "saeedkolivand/claude-usage-streamdeck-plugin 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-23"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-24 22 → 2026-12-23 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `67b5fa9675fb` · [字段定义](../../DATASET.md)*
