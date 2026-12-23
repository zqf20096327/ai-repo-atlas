# HyunSeob/droidpod

⭐ 871 · Java · MIT · 推送 2026-12-22 · [GitHub](https://github.com/HyunSeob/droidpod) · [官网](https://hyunseob.github.io/droidpod/) · 个人维护

**把闲置安卓手机变成 AI Agent 可控的远程 MCP 服务器**

一个安卓应用（APK）：在手机端内嵌 MCP 服务器，通过 Streamable HTTP + OAuth 2.0 暴露 23 个工具，让远程 AI Agent 打开原生应用、读取屏幕树/截图、回复通知、执行点击与输入。依赖 Tailscale 提供网络端点（Public Funnel 或 Tailnet Only）。安全机制包括六位配对码同意页、Sensitive App Guard 保护应用列表、Pause/Revoke All 立即断连、本地活动记录，以及可选音量键暂停。支持 Android 9+，无需 PC 与 root；早期版本存在截图授权、PIN 输入等已知限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 手机端内嵌 MCP 服务器，提供 23 个工具（屏幕读取、点击输入、通知回复等）
- Streamable HTTP + OAuth 2.0 远程接入，配六位配对码同意页
- Sensitive App Guard 保护应用、Pause/Revoke All 与本地活动记录
- 通知 webhook 可将指定应用的新提醒转发到自有端点

## 适用场景

- 让 Agent 帮我汇总手机上错过的通知并代为回复
- 出差时远程让 Agent 查手机上的订单、日历和优惠券
- 通过 webhook 把某些应用的通知转发到自己的自动化流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12:  MCP Streamable HTTP + OAuth 2.0
> L14: Turn a spare Android phone into a remote MCP server. Your agent can open native apps,
> L157: |MCP tools|All 23 tools, selectors, list reading, scripts, screen trees, action results and safety checks|

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/droidpod 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 956
    line [17, 196, 297, 404, 516, 559, 584, 618, 750, 871]
```

2026-12-14 17 → 2026-12-23 871（+854）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2e15baf5cd13` · [字段定义](../../DATASET.md)*
