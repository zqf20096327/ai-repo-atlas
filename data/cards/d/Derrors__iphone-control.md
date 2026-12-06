# Derrors/iphone-control

⭐ 339 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Derrors/iphone-control) · [官网](https://derrors.github.io/iphone-control/en/) · 个人维护 · 中文 README

**让 AI agent 通过 USB/Wi-Fi 控制真实 iPhone/iPad 的 MCP 服务器**

单个 Rust 二进制，在 Linux/macOS 上运行一个守护进程，通过 USB 或 Wi-Fi 驱动真实 iPhone/iPad，并以 MCP 工具（18 个，支持批量）供 Claude Code、Codex 等 MCP 客户端调用。iOS 27+ 走原生控制（辅助功能读取屏幕、HID 注入点击、CoreDevice 启动应用，无需 Apple ID 与签名）；iOS 17–26 走 WebDriverAgent（免费 Apple ID 签名，7 天自动重签）。支持多设备并行命名实例、人工暂停/接管/中途插话、支付删除等操作需人工确认，可选浏览器控制页提供约 60 fps 实时画面。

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

- iOS 27+ 原生控制：无需 Xcode、付费开发者账号、越狱或 Apple ID
- 18 个 MCP 工具与 iphone_batch 批量调用，减少往返与 token 消耗
- 人工掌控机制：暂停/接管/运行中插话（task say），高风险操作需确认
- 多设备并行实例、断连/重启自恢复、可选 Telegram/Bark 告警

## 适用场景

- 让 Claude Code 或 Codex 操作备用 iPhone 完成设置、查邮件等任务
- 在 Linux 机器上组建多台 iOS 设备的自动化测试农场
- 远程通过 HTTP MCP 控制另一台机器上连接的手机
- QA 场景下用 Web Inspector JS 工具查看 App 控制台与 DOM

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L35: iphone-control gives AI agents direct, reliable control over real iPhones and iPads in **one Rust binary** on Linux
> L41: |**Device control** (core)|A long-running daemon owns the phone over USB or Wi-Fi and serves the MCP tools; recover
> L74: - **On this machine**: Claude Code, Codex or any MCP client over stdio; ships with an official layered Agent Skill 

## 星数曲线

```mermaid
xychart-beta
    title "Derrors/iphone-control 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 4 --> 369
    line [34, 37, 39, 40, 41, 42, 44, 45, 52, 53, 57, 90, 91, 97, 126, 174, 194, 202, 214, 222, 339]
```

2026-11-08 34 → 2026-12-06 339（+305）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ff9d45fbcad2` · [字段定义](../../DATASET.md)*
