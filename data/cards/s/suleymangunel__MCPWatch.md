# suleymangunel/MCPWatch

⭐ 3 · C · MIT · 推送 2026-12-16 · [GitHub](https://github.com/suleymangunel/MCPWatch) · [官网](https://suleymangunel.github.io/MCPWatch/install/) · 个人维护 · 中文 README

**把 ESP32-S3 手表变成 MCP 服务器，在手腕上审批与应答 Claude/Codex**

为 Waveshare ESP32-S3-Touch-AMOLED-2.06 手表提供的固件，在表内运行 MCP 服务器（JSON-RPC 2.0 over HTTP，HMAC 签名请求）。当 Claude Code、Claude Desktop 或 Codex 需要决策或短答复时，手表震动显示问题，用户以按钮、屏幕键盘回复；提供 notify/ask_choice/ask_text/screenshot/live_listen 等 8 个工具。支持 Wi-Fi 直连、深睡队列（问题最长保留 24 小时）与蓝牙 Hardware Buddy 三条通道。限制：需指定型号硬件，浏览器安装固件需 Chrome/Edge/Opera 与 USB-C 数据线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手表本体运行 MCP 服务器，提供 ask_choice/ask_text/notify/screenshot/live_listen 等 8 个工具
- Claude Desktop 经蓝牙 Hardware Buddy 协议在腕上审批权限请求
- 深睡队列机制：手表休眠时问题保留最多 24 小时，唤醒后取回
- macOS/Windows 上除系统自带工具外不在电脑安装任何组件

## 适用场景

- 在 Claude Code/Codex 执行敏感操作时于手腕上按 Allow/Deny 审批
- 构建完成或测试失败时通过 notify 在腕上收到通知
- 把手表麦克风当作电脑的远程实时麦克风使用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **Approval on the wrist.** MCPWatch is firmware for the Waveshare **ESP32-S3-Touch-AMOLED-2.06** smart watch
> L22: that runs a **Model Context Protocol (MCP) server on the watch itself**. When Claude (Claude Code or Claude
> L153: |1|**MCP server** — JSON-RPC 2.0 over HTTP; signed requests (`MCPW-HMAC`, the token never sent), a plain `Bearer` 

## 星数曲线

```mermaid
xychart-beta
    title "suleymangunel/MCPWatch 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4a274e34bb78` · [字段定义](../../DATASET.md)*
