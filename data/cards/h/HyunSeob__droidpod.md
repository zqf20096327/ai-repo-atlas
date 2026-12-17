# HyunSeob/droidpod

⭐ 516 · Java · MIT · 推送 2026-12-17 · [GitHub](https://github.com/HyunSeob/droidpod) · [官网](https://hyunseob.github.io/droidpod/) · 个人维护

**把备用 Android 手机变成远程 MCP 服务器供 AI agent 使用**

DroidPod 以单个 APK 的形式在 Android 手机本机运行 MCP 服务器（Streamable HTTP + OAuth 2.0），使远程 agent 能够打开原生应用、读取屏幕内容、回复通知，无需电脑与 root。授权依赖 Accessibility 与通知权限，通过 Tailscale 提供网络入口，内置 Sensitive App Guard、活动记录与 Pause/Revoke 控制开关。要求 Android 9+ 的 ARM 设备，无法解锁屏幕锁，部分厂商对后台服务有限制。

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

- 单 APK 在手机本机运行 MCP 服务器，提供 20 个工具
- OAuth 2.0 配对（六位配对码）与 Tailscale 网络接入
- Sensitive App Guard 默认拦截银行/认证/密码管理类应用
- 通知 webhook 可将选定应用的新提醒转发到自有端点

## 适用场景

- 让 AI agent 代为读取并汇总错过的手机通知
- 通过对话让 agent 在手机上跨应用查找并发送信息
- 自建通知 webhook 驱动的事件式工作流

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  MCP Streamable HTTP + OAuth 2.0
> L13: Turn a spare Android phone into a remote MCP server. Your agent can open native apps,
> L141: |MCP tools|All 20 tools, selectors, list reading, scripts, screen trees, action results and safety checks|

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/droidpod 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 442
    line [17, 196, 297, 404]
```

2026-12-14 17 → 2026-12-17 404（+387）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8a66fe7df70d` · [字段定义](../../DATASET.md)*
