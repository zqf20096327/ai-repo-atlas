# onekapisch/Tokens-4-Breakfast

⭐ 30 · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/onekapisch/Tokens-4-Breakfast) · [官网](https://www.tokens4breakfast.app) · 组织维护

**Mac 菜单栏应用：汇总 11 家 AI 工具的用量、花费与限额**

面向使用 AI 工具的 macOS 用户，在菜单栏实时显示各家服务的用量、订阅花费与限额余量：读取本地会话文件或使用 API key 连接 11 家 provider，按官方 API 费率将订阅用量折算为等价金额，提供 5 小时/周限额的 pace 标记与耗尽时间预测、订阅价值估算、桌面小组件、CSV 导出与预算告警。免费版支持 1 个 provider，Pro 为一次性付费 $14.99 解锁全部功能。数据存于本地 SQLite，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 菜单栏实时显示 provider 花费、限额余量与耗尽时间预测
- 订阅用量按各模型公开 API 费率折算为等价金额
- 本地 SQLite 存储，无遥测，出站请求全部记录于隐私审计日志
- 从刘海屏批准 Claude Code/Codex 的权限请求（Pro）

## 适用场景

- 同时订阅 Claude、ChatGPT、Cursor 等多个服务时汇总总花费
- 在 agent 长任务运行前预判 5 小时/周限额何时耗尽
- 评估订阅套餐折算为 API 用量后是否划算
- 为工作会话设预算并在达到 80%/100% 时收到提醒

## 场景标签

 · 领域:开发者工具/AI 用量与花费监控

## 证据(README 行号)

> L3: **AI spend, tokens and rate limits across 11 providers, in one private Mac menu bar app.**
> L97: |Provider|What it reports|How it connects|
> L118: |**Price**|$0, no time limit|**$14.99 one-time**, no subscription|

## 星数曲线

```mermaid
xychart-beta
    title "onekapisch/Tokens-4-Breakfast 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-04", "2026-12-05", "2026-12-21"]
    y-axis "stars" 25 --> 31
    line [26, 27, 29, 30, 30]
```

2026-11-22 26 → 2026-12-21 30（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `edba07920071` · [字段定义](../../DATASET.md)*
