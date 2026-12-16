# HyunSeob/droidpod

⭐ 297 · Java · MIT · 推送 2026-12-15 · [GitHub](https://github.com/HyunSeob/droidpod) · [官网](https://hyunseob.github.io/droidpod/) · 个人维护

**把闲置 Android 手机变成远程 MCP 服务器供 AI agent 操作**

一个 Android 应用（APK），在手机本机运行 MCP 服务器，通过 Streamable HTTP 与 OAuth 2.0 暴露接口，让远程 agent 读取屏幕（Accessibility 树与截图）、操作应用、读取通知并使用通知内联回复。内嵌 Tailscale Funnel 提供公网或仅 tailnet 的 HTTPS 端点，TLS 在手机上终结。提供 13 个 MCP 工具、六位配对码授权、Sensitive App Guard 屏蔽银行/密码管理类应用、可选通知 webhook。要求 Android 9+ arm64 备用手机与支持远程 MCP 的客户端。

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

- 手机本机运行 MCP 服务器，无需 PC 与 root，HTTPS+OAuth 2.0 远程连接
- agent 可读取屏幕树/截图、打开应用、回复通知（13 个 MCP 工具）
- 六位配对码授权与 Sensitive App Guard 默认屏蔽银行/认证类应用
- 内嵌 Tailscale Funnel，支持 Public Funnel 与 Tailnet Only 两种暴露模式

## 适用场景

- 让远程 agent 帮我读通知、总结错过消息并代为回复
- 让 agent 在手机上查找预订信息并发到聊天应用
- 外出时用手机充当 agent 的实体操作端

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Turn a spare Android phone into a remote MCP server. Your agent can open native apps,
> L11:  MCP Streamable HTTP + OAuth 2.0
> L40: DroidPod runs the MCP server on the phone itself. You can leave the phone on Wi-Fi

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/droidpod 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 325
    line [17, 196, 297]
```

2026-12-14 17 → 2026-12-16 297（+280）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `0c36b05dbfc0` · [字段定义](../../DATASET.md)*
