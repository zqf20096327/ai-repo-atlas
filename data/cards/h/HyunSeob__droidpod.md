# HyunSeob/droidpod

⭐ 584 · Java · MIT · 推送 2026-12-19 · [GitHub](https://github.com/HyunSeob/droidpod) · [官网](https://hyunseob.github.io/droidpod/) · 个人维护

**把闲置安卓手机变成 AI agent 的远程 MCP 服务器**

DroidPod 是一个 Android 应用，在手机本机运行 MCP 服务器（Streamable HTTP + OAuth 2.0），让远程 AI agent 通过 HTTPS 打开原生应用、读取屏幕、回复通知，共提供 23 个工具。无需连接电脑或 root，支持只读与控制两级权限、敏感应用保护、暂停/撤销访问与本地活动记录。需 Android 9+ ARM 设备、Tailscale 账号及支持远程 MCP 的客户端；Android 12/14 暂无设备报告，无法输入锁屏密码。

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

- 手机本机运行 MCP 服务器，提供 23 个工具，TLS 在手机上终止
- OAuth 2.0 六位配对码授权，支持 Public Funnel 与 Tailnet Only 两种连接模式
- 只读/控制两级权限、Sensitive App Guard、本地活动日志与 Pause/Revoke All 停止机制
- 通知 webhook 可将所选应用的新通知转发到自有端点

## 适用场景

- 让 agent 读取并总结错过的手机通知
- 让 agent 代为回复消息或在聊天应用中发送地址等信息
- 在外出时远程查询手机上的预订、优惠券等应用内容

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Turn a spare Android phone into a remote MCP server. Your agent can open native apps,
> L12:  MCP Streamable HTTP + OAuth 2.0
> L147: |MCP tools|All 23 tools, selectors, list reading, scripts, screen trees, action results and safety checks|

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/droidpod 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 640
    line [17, 196, 297, 404, 516, 559, 584]
```

2026-12-14 17 → 2026-12-20 584（+567）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ca169d392535` · [字段定义](../../DATASET.md)*
