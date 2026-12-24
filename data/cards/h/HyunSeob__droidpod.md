# HyunSeob/droidpod

⭐ 921 · Java · MIT · 推送 2026-12-23 · [GitHub](https://github.com/HyunSeob/droidpod) · [官网](https://hyunseob.github.io/droidpod/) · 个人维护

**把备用 Android 手机变成远程 MCP 服务器，供 AI agent 操作**

一个 Android 应用（APK），在手机本地运行 MCP 服务器，通过 Streamable HTTP 与 OAuth 2.0 暴露接口，使配对的 AI agent 能打开原生应用、读取屏幕树或截图、回复通知、执行点按/输入等操作。依赖 Tailscale 提供网络与 HTTPS 证书，支持 Tailnet Only 私有端点或 Public Funnel 公网暴露。内置六位配对码授权、受保护应用守卫、Pause/Revoke、活动记录等安全机制，提供 26 个 MCP 工具。要求 Android 9+ 设备，通过 GitHub Releases 安装 APK。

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

- 手机端内嵌 MCP 服务器，无需 PC 与 root
- OAuth 2.0 + 六位配对码授权，支持只读与控制两级权限
- 26 个 MCP 工具，含屏幕树读取、通知内联回复与安全检查
- 通知 webhook 可将选定应用的新通知转发到自定义端点

## 适用场景

- 让 agent 代读并汇总错过的手机通知
- 通过对话让 agent 在手机应用中查询并发送消息
- 将备用手机作为自托管的 agent 设备操作节点

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Turn a spare Android phone into a remote MCP server. Your agent can open native apps,
> L42: DroidPod runs the MCP server on the phone itself. You can leave the phone on Wi-Fi
> L49: |How the agent connects|Through the computer’s ADB tools|Over HTTPS with MCP and OAuth|

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/droidpod 星数(近 11 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 1011
    line [17, 196, 297, 404, 516, 559, 584, 618, 750, 871, 921]
```

2026-12-14 17 → 2026-12-24 921（+904）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d4ac0960a8df` · [字段定义](../../DATASET.md)*
