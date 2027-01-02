# HyunSeob/droidpod

⭐ 1,260 · Java · MIT · 推送 2027-01-01 · [GitHub](https://github.com/HyunSeob/droidpod) · [官网](https://hyunseob.github.io/droidpod/) · 个人维护

**把闲置安卓手机变成远程 MCP 服务器，供 AI agent 控制手机**

一个安卓应用（APK），将备用手机变为远程 MCP 服务器：手机内嵌 HTTPS 服务器，通过无障碍服务读取屏幕文本与截图、打开原生应用、回复通知、操作托管浏览器。传输采用 MCP Streamable HTTP 与 OAuth 2.0，依赖 Tailscale 提供公网（Public Funnel）或私有（Tailnet Only）端点。安装需 Android 9+ 设备、授予无障碍与通知权限，通过六位配对码在同意页完成客户端配对；提供通知 webhook、Take Control 人工接管、Pause 停止与客户端撤销机制。无法输入 PIN/图案/密码。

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

- 单个 APK 内嵌 HTTPS 服务器，无需 PC 或 root
- agent 可读取屏幕文本/截图、点击、回复通知内联操作
- MCP Streamable HTTP + OAuth 2.0 远程接入，支持多 Browser Space 并行
- 通知 webhook 转发与 Take Control/Pause 等安全控制

## 适用场景

- 让远程 agent 帮我在手机上查通知、回消息、订餐厅
- 用备用手机安全地隔离 agent 的操作环境
- 把手机通知通过 webhook 接入自己的自动化流程

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Turn a spare Android phone into a remote MCP server. Your agent can open native apps,
> L72:  **Pair your agent.** Add the phone’s **MCP URL** to your client as a remote connector.
> L108: The embedded server terminates HTTPS on the phone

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f0a90286e166` · [字段定义](../../DATASET.md)*
