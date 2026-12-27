# HyunSeob/droidpod

⭐ 1,027 · Java · MIT · 推送 2026-12-26 · [GitHub](https://github.com/HyunSeob/droidpod) · [官网](https://hyunseob.github.io/droidpod/) · 个人维护

**把闲置安卓手机变成远程 MCP 服务器供 AI agent 操作**

DroidPod 是一个安卓应用（APK），将闲置 Android 9+ 手机变为远程 MCP 服务器：内嵌 HTTPS 服务端，通过 Accessibility 读取屏幕、读取与回复通知、检索已安装应用、操作受管浏览器。支持 Streamable HTTP 与 OAuth 2.0，经 Tailscale 提供公网 Funnel 或仅限 tailnet 的私有接入，含六位数配对码、Sensitive App Guard、Pause/Revoke 等安全控制，并提供通知 webhook 转发与可选 agent skill。已知限制：无法输入 PIN/图案/密码。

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

- 一个 APK 将 Android 9+ 手机变为远程 MCP 服务器（Streamable HTTP + OAuth 2.0）
- agent 可读取屏幕文本/截图、读取并内联回复通知、跨应用发送消息
- Tailscale 双接入模式：Public Funnel 公网或 Tailnet Only 私有
- 通知 webhook 转发与配对码、受保护应用、Pause 等安全机制

## 适用场景

- 让 agent 汇总错过的通知并代为回复
- 通过自然语言让 agent 在手机上查信息、发消息
- 把通知事件转发到自己的 webhook 做自动化流程
- 在 Android 上以受管浏览器执行 web 任务

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12:  MCP Streamable HTTP + OAuth 2.0
> L14: Turn a spare Android phone into a remote MCP server. Your agent can open native apps,
> L69:  **Pair your agent.** Add the phone’s **MCP URL** to your client as a remote connector.

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/droidpod 星数(近 14 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 1128
    line [17, 196, 297, 404, 516, 559, 584, 618, 750, 871, 921, 948, 979, 1027]
```

2026-12-14 17 → 2026-12-27 1,027（+1,010）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `753f265b4263` · [字段定义](../../DATASET.md)*
