# bozdemir/claude-usage-widget

⭐ 92 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/bozdemir/claude-usage-widget) · [官网](https://pypi.org/project/claude-usage-widget/) · 个人维护

**给 Claude Code 用户的桌面用量悬浮窗：显示额度、成本与燃烧率告警**

基于 Qt（随包自带 PySide6）的置顶桌面小组件，读取 Claude Code 已登录的凭据与 `/api/oauth/usage` 端点，展示 5 小时会话与每周额度、重置倒计时、逐轮成本滚动条、每模型当日花费与 prompt cache 节省额。提供燃烧率预测、快烧/token 激增/重试风暴徽章、75% 与 90% 桌面通知，以及 90 天/52 周历史热图。无需 API key，无遥测。支持 11 种主题、bars/gauge/细条三种视图，可选接入本地 OpenAI Codex 作为第二数据源，并输出 webhook、本地 JSON API 与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Claude Code 登录凭据与官方 usage 端点，无需 API key
- 逐轮成本滚动条与每模型当日花费、缓存节省统计
- 燃烧率预测与 75%/90% 阈值桌面通知、异常检测
- Webhook（Slack/Discord）、本地 JSON API 与 `--json/--export csv` CLI

## 适用场景

- 长时间用 Claude Code 干活时随时掌握 5 小时与周额度余量
- 按模型统计当日 token 花费并设置月度预算
- 在额度耗尽前通过燃烧率预测与告警提前安排任务
- 把用量数据接入 tmux/polybar/waybar 状态栏

## 场景标签

 · 领域:开发者工具/LLM 用量监控

## 证据(README 行号)

> L5: An always-on-top desktop widget for your Claude Code session and weekly limits, live cost and burn rate,
> L65: - 5-hour session and weekly utilization from Claude Code's `/api/oauth/usage` endpoint, the data the claude.ai usag
> L88: - Webhooks to Slack, Discord or any URL on thresholds, daily reports, anomalies, budget projections and burn alerts

## 星数曲线

```mermaid
xychart-beta
    title "bozdemir/claude-usage-widget 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 87 --> 93
    line [88, 90, 91, 92, 91, 92, 92]
```

2026-12-16 88 → 2027-01-02 92（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a6206304b919` · [字段定义](../../DATASET.md)*
