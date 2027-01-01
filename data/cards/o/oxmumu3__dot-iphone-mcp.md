# oxmumu3/dot-iphone-mcp

⭐ 9 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/oxmumu3/dot-iphone-mcp) · [官网](https://www.npmjs.com/package/@oxmumu3/dot-iphone-mcp) · 个人维护 · 中文 README

**零依赖 MCP 服务器：让桌面 AI Agent 直连 iPhone 并支持灵动岛审批**

以 stdio JSON-RPC 2.0 MCP 服务器形式运行，向桌面 AI Agent 暴露 13 个工具，覆盖 iPhone 日历、提醒、闹钟/计时、联系人、HealthKit 健康摘要、地图搜索与 iOS 快捷指令。写操作走暂存审批模型：在 iPhone 锁屏/灵动岛（Live Activity）弹出确认卡片，等待用户「准奏/取消」。本机桥监听 127.0.0.1 回环并要求 Bearer token，跨网访问自动下载 cloudflared 建隧道；推送通知经无状态 Cloudflare Worker 中继（零存储），可自托管或关闭。配套 DSH Dot iOS 应用完成配对。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 MCP 工具，读操作直读、写操作经 iPhone 卡片审批
- 灵动岛/锁屏 Live Activity 审批卡（准奏/取消，最长等待 120s）
- Sentinel 防护：回环限制、写操作 fail-closed、密钥泄露熔断扫描
- 同 Wi-Fi 直连 LAN，5G 跨网自动 cloudflared 隧道，零 Homebrew

## 适用场景

- 让 Claude Code/Cursor 等 Agent 查询和写入 iPhone 日历、提醒事项
- Agent 执行写操作前在手机灵动岛弹卡人工批准
- 把 HealthKit 步数、睡眠、心率数据接入 Agent 的每日简报
- 通过组合卡一键编排晨间/差旅多步骤任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: Give **Claude Code**, **Codex**, **Cursor**, **Antigravity**, **DeepSeek Harness**, **WorkBuddy**, **千问办公**, and **
> L59: ## 13 Exposed MCP Tools
> L111: |**iPhone 系统能力 MCP**（当前项目）|`oxmumu3/dot-iphone-mcp`|零中心服务器让电脑 AI Agent 直连 iPhone 日历/提醒/健康/捷径与灵动岛审批|

## 星数曲线

```mermaid
xychart-beta
    title "oxmumu3/dot-iphone-mcp 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-20", "2026-12-24", "2026-12-28", "2027-01-01"]
    y-axis "stars" 4 --> 10
    line [5, 6, 7, 8, 9, 9]
```

2026-12-05 5 → 2027-01-01 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `faaac1407b71` · [字段定义](../../DATASET.md)*
