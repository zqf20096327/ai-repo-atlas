# HyunSeob/droidpod

⭐ 1,215 · Java · MIT · 推送 2026-12-31 · [GitHub](https://github.com/HyunSeob/droidpod) · [官网](https://hyunseob.github.io/droidpod/) · 个人维护

**把闲置 Android 变成远程 MCP 服务器供 AI agent 控制**

将一台闲置 Android 手机转为远程 MCP 服务器：内嵌 HTTPS 服务器运行在手机上，无需 PC 与 root，通过 Streamable HTTP + OAuth 2.0 接入支持远程 MCP 的客户端。Agent 可打开原生应用、以文本或截图读取屏幕、回复通知、操作受管浏览器；提供通知 webhook 转发、敏感应用保护、配对码与暂停/撤销等安全机制。以单个 APK 分发（约 200 MB），需 Tailscale 账号与 Android 9+ 设备。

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

- 单个 APK 在手机上运行 MCP 服务器，无需 PC 常开与 root
- Streamable HTTP + OAuth 2.0 远程接入，六位配对码与敏感应用保护
- 支持通知读取与内联回复、受管浏览器后台执行、截图/文本读屏
- 通知 webhook 可将所选应用的新通知转发到自有端点

## 适用场景

- 让 AI agent 帮我汇总漏掉的通知并代为回复
- 让 agent 在手机上查询订单、比价并发消息给家人
- 通过自建 webhook 把特定应用的通知推送到自己的服务

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Turn a spare Android phone into a remote MCP server. Your agent can open native apps,
> L71:  **Pair your agent.** Add the phone’s **MCP URL** to your client as a remote connector.
> L107: The embedded server terminates HTTPS on the phone

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/droidpod 星数(近 19 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 1334
    line [17, 196, 297, 404, 516, 559, 584, 618, 750, 871, 921, 948, 979, 1027, 1061, 1118, 1177, 1215, 1215]
```

2026-12-14 17 → 2027-01-02 1,215（+1,198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f06c799704d4` · [字段定义](../../DATASET.md)*
