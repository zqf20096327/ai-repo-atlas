# Derrors/iphone-control

⭐ 649 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Derrors/iphone-control) · [官网](https://derrors.github.io/iphone-control/en/) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 控制真实 iPhone/iPad 的 Rust 工具**

单个 Rust 二进制，运行于 Linux 与 macOS，通过 MCP 服务器向 AI 客户端提供 18 个 iPhone/iPad 控制工具（点击、滑动、输入、启动应用、批量 20 步等），支持 USB 与 Wi-Fi、多设备并行实例。iOS 27+ 使用系统辅助功能与 HID 原生控制，无需在手机安装任何东西；iOS 17–26 经免费 Apple ID 签名的 WebDriverAgent。含人工接管/审批机制、断连自恢复、Telegram/Bark 告警、doctor 健康检查与可选浏览器控制页（约 60fps）。需 macOS 11+ 或 x86_64/arm64 Linux；Linux 需系统 usbmuxd。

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

- 18 个 MCP 工具与 iphone_batch 单次最多 20 步批量操作
- iOS 27+ 原生控制，无需手机端安装；iOS 17–26 走 WebDriverAgent
- 人工审批机制：支付/删除/发送前须等待用户确认
- 无人值守自恢复（重插/重启/断连/USB-Wi-Fi 切换）与多设备实例

## 适用场景

- 让 Claude Code 或 Codex 以自然语言操作真机完成 iOS 任务
- 在 Linux 机器上无人值守批量自动化真机操作
- 通过浏览器控制页实时查看并接管手机屏幕

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  One Rust binary for Linux and macOS. Controls iPhones and iPads over USB or Wi-Fi.
> L37: - **Built for agents.** There are 18 MCP tools. Elements can be tapped by their text, and typed text is read back t
> L59:  Architecture: AI clients use iphone-control mcp over stdio, and the optional control page serves browsers and remo

## 星数曲线

```mermaid
xychart-beta
    title "Derrors/iphone-control 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 709
    line [45, 52, 53, 57, 90, 91, 97, 126, 174, 194, 202, 214, 222, 339, 447, 488, 552, 564, 575, 588, 596, 607, 611, 637, 649]
```

2026-11-20 45 → 2026-12-19 649（+604）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `cf94449d06f6` · [字段定义](../../DATASET.md)*
