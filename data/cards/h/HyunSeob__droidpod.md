# HyunSeob/droidpod

⭐ 750 · Java · MIT · 推送 2026-12-21 · [GitHub](https://github.com/HyunSeob/droidpod) · [官网](https://hyunseob.github.io/droidpod/) · 个人维护

**把闲置 Android 手机变成 AI agent 可操作的远程 MCP 服务器**

单个 APK 在手机本地运行 MCP 服务器，通过 HTTPS、OAuth 2.0 与 Streamable HTTP 暴露 23 个工具，让远程 agent 读取屏幕、通知和应用列表，执行点击、输入、内联回复等操作，并可将新通知经 webhook 转发到用户自己的端点。连接依赖 Tailscale 提供 MagicDNS 与证书；手机端提供 Pause、Revoke All、Sensitive App Guard、活动记录等控制。运行于 Android 9+ 的 ARM 设备，无需 PC 与 root，项目自述仍处早期发布阶段。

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

- 手机本地运行 MCP 服务器，一个 APK 无需 PC 与 root
- 23 个 MCP 工具：屏幕树读取、截图、点击输入、通知内联回复
- OAuth 2.0 + 六位配对码授权，支持 Pause/Revoke All 即时收回访问
- Sensitive App Guard 保护指定应用，webhook 转发通知到自建端点

## 适用场景

- 出门在外让 agent 代读并回复手机上的消息和通知
- 让 agent 在手机应用里完成查询、下单等操作
- 通过 webhook 把指定应用的通知推送到自己的服务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12:  MCP Streamable HTTP + OAuth 2.0
> L14: Turn a spare Android phone into a remote MCP server. Your agent can open native apps,
> L41: DroidPod runs the MCP server on the phone itself. You can leave the phone on Wi-Fi

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/droidpod 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 823
    line [17, 196, 297, 404, 516, 559, 584, 618, 750]
```

2026-12-14 17 → 2026-12-22 750（+733）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c940f23de941` · [字段定义](../../DATASET.md)*
