# Derrors/iphone-control

⭐ 761 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Derrors/iphone-control) · [官网](https://derrors.github.io/iphone-control/en/) · 个人维护 · 中文 README

**让 AI agent 通过 USB/Wi-Fi 控制真实 iPhone/iPad 的 MCP 服务器**

单个 Rust 二进制，提供 MCP 服务器与后台守护进程，让 Claude Code、Codex 等 AI 客户端操作真实 iPhone/iPad：iOS 27+ 原生控制（辅助功能读屏、HID 注入触摸、CoreDevice 启动应用），iOS 17–26 经由免费 Apple ID 签名的 WebDriverAgent。提供 18 个 MCP 工具（截图、点击、滑动、输入、批量 20 步等），支持多设备并行、无人值守自恢复、人工审批介入，以及可选的浏览器 60fps 控制页。面向想把 AI agent 接到真实 iOS 设备上执行任务的开发者。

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

- 18 个 MCP 工具，iphone_batch 单次调用最多 20 步
- iOS 27+ 手机端无需安装任何东西，USB/Wi-Fi 秒级切换
- 支付/删除/发送类操作需人工审批，支持中途接管与转向
- 无人值守：重插、重启、断连自恢复，Telegram/Bark 告警与 doctor 健康检查

## 适用场景

- 让 Claude Code 在真实 iPhone 上完成设置、查询、应用操作等任务
- 在 Linux 上构建 iOS GUI 自动化工作流
- 多设备并行运行多个 agent 做手机端回归测试
- 通过浏览器控制页实时观看手机屏幕并下达任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L2:  iphone-control: Let AI agents operate real iPhones and iPads over USB or Wi-Fi
> L37: - **Built for agents.** There are 18 MCP tools. Elements can be tapped by their text, and typed text is read back t
> L59:  Architecture: AI clients use iphone-control mcp over stdio, and the optional control page serves browsers and remo

## 星数曲线

```mermaid
xychart-beta
    title "Derrors/iphone-control 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 831
    line [57, 90, 91, 97, 126, 174, 194, 202, 214, 222, 339, 447, 488, 552, 564, 575, 588, 596, 607, 611, 637, 649, 683, 698, 714, 735, 761]
```

2026-11-25 57 → 2026-12-24 761（+704）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c600f35f0bca` · [字段定义](../../DATASET.md)*
