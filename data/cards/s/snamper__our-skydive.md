# snamper/our-skydive

⭐ 3 · PowerShell · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/snamper/our-skydive) · 个人维护 · 中文 README

**面向 AI Agent 的跨平台无头桌面控制执行网关，HTTP/WS/gRPC/MCP 直连**

以单文件守护进程形态提供无头 Computer Use 与主机桌面控制服务，暴露 HTTP REST、WebSocket、SSE/MJPEG 流、gRPC 与 MCP（26 个工具）接入方式，任意模型或客户端可直连调用。功能覆盖窗口控制、后台截屏、找图/找色/OCR、键鼠派发、进程与服务管理、DNS 优选、防火墙托管、文件检索、定时任务排程、Bark/企微/飞书/Webhook 通知中心。检测到人工操作键鼠时自动退让，默认无 Key 免密模式，命令默认 readonly，可一键开启单 Key 保护。提供 full/lite 两个版本变体，覆盖 Windows/macOS/Linux 多架构预编译包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件无头守护进程，HTTP/WebSocket/gRPC/MCP 四协议（26 个 MCP 工具）
- 后台操控与人工优先：检测人工键鼠操作自动退让，幂等键防重复点击
- 内置巡检、文件检索、定时任务、找图/OCR 与 Bark/企微/飞书/Webhook 通知中心
- 模型无关 BYOM，任意大模型与 Python/Go/Java/curl 可直连

## 适用场景

- 让 AI 客户端通过 MCP 直接看屏幕、读文字、操作桌面
- 对企业微信、飞书、QQ 等 IM 桌面客户端做自动化消息处理
- 对接运维平台采集硬件与网络状态并定时巡检告警
- 家庭场景下对儿童上网与老人电脑做看护提醒

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: **Our-Skydive** 是一款面向 **AI Agent（Computer Use）、桌面自动化（RPA）、IM 客户端协同、日常与远程运维及家庭数字守护** 的跨平台无头电脑控制执行服务（Headless Compute
> L32: |**接入方式与模型（BYOM）**|多为内置交互面板，主要服务特定 AI 对话流|**完全模型无关**，同时提供 **HTTP / WebSocket / SSE / MJPEG 实时流 / gRPC / MCP（26 工具）*

## 星数曲线

```mermaid
xychart-beta
    title "snamper/our-skydive 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `dad655466422` · [字段定义](../../DATASET.md)*
