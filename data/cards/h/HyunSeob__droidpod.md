# HyunSeob/droidpod

⭐ 979 · Java · MIT · 推送 2026-12-25 · [GitHub](https://github.com/HyunSeob/droidpod) · [官网](https://hyunseob.github.io/droidpod/) · 个人维护

**把闲置 Android 手机变成远程 MCP 服务器的 APK 应用**

DroidPod 将一部闲置的 Android 9+ 手机变为远程 MCP 服务器：手机内嵌 HTTPS 服务器，通过无障碍服务与通知访问让配对的 agent 读取屏幕、打开原生应用、回复通知、操作购物车与日历等。连接基于 Streamable HTTP 与 OAuth 2.0，经 Tailscale 提供公开（Public Funnel）或私有（Tailnet Only）两种访问模式。限制包括无法输入 PIN/图案/密码，唤醒与截屏因设备而异。以单个 APK 分发，无需 PC 与 root。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 APK 部署，手机自跑服务器，无需 USB 调试或常开电脑
- MCP Streamable HTTP + OAuth 2.0，六位配对码与同意页授权
- 提供通知 webhook 转发、Protected App 守卫、浏览器接管与 Pause/Revoke 等安全控制

## 适用场景

- 让远程 agent 汇总错过的通知并代为回复
- agent 代查预订信息并转发到聊天应用
- 通过 webhook 把指定应用的通知推送到自有服务端

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12:  MCP Streamable HTTP + OAuth 2.0
> L14: Turn a spare Android phone into a remote MCP server. Your agent can open native apps,
> L65:  **Pair your agent.** Add the phone’s **MCP URL** to your client as a remote connector.

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/droidpod 星数(近 13 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 1075
    line [17, 196, 297, 404, 516, 559, 584, 618, 750, 871, 921, 948, 979]
```

2026-12-14 17 → 2026-12-26 979（+962）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4c9a3f1d5a8c` · [字段定义](../../DATASET.md)*
