# HyunSeob/droidpod

⭐ 1,118 · Java · MIT · 推送 2026-12-29 · [GitHub](https://github.com/HyunSeob/droidpod) · [官网](https://hyunseob.github.io/droidpod/) · 个人维护

**把闲置安卓手机变成 AI agent 可远程操控的 MCP 服务器**

单个 APK 应用，将一台备用 Android 手机（9+，arm64/armeabi-v7a/x86_64）变成远程 MCP 服务器：内置 HTTPS 服务，无需 PC 与 root，通过 Streamable HTTP + OAuth 2.0 暴露给支持远程 MCP 的客户端。Agent 可打开原生应用、以文本或截图读取屏幕、回复通知、操作受管浏览器中的脚本任务；支持通知 webhook 转发、Take Control 人工接管、六位配对码与敏感应用保护等安全机制。网络接入依赖 Tailscale（Public Funnel 云连接或 Tailnet Only 私有模式）。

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

- 单 APK 将备用 Android 变为远程 MCP 服务器，无需 PC 与 root
- Agent 可读屏（文本/截图）、打开应用、回复通知、操作受管浏览器
- Streamable HTTP + OAuth 2.0，配对码与敏感应用保护
- 通知 webhook 可将选定应用的新通知转发到自有端点

## 适用场景

- 让 agent 帮我汇总漏掉的通知并代为回复
- 出差时让 agent 在备用机上查订单、比价并发消息
- 通过 webhook 把指定应用的通知接入自己的自动化流程

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Turn a spare Android phone into a remote MCP server. Your agent can open native apps,
> L12:  MCP Streamable HTTP + OAuth 2.0
> L71:  **Pair your agent.** Add the phone’s **MCP URL** to your client as a remote connector.

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/droidpod 星数(近 16 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 1228
    line [17, 196, 297, 404, 516, 559, 584, 618, 750, 871, 921, 948, 979, 1027, 1061, 1118]
```

2026-12-14 17 → 2026-12-30 1,118（+1,101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `54933e495f93` · [字段定义](../../DATASET.md)*
