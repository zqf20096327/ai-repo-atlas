# Derrors/iphone-control

⭐ 794 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Derrors/iphone-control) · [官网](https://derrors.github.io/iphone-control/en/) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 控制真实 iPhone/iPad 的工具**

单个 Rust 二进制，运行于 Linux 和 macOS（Windows 实验性），通过 MCP 提供 18 个工具驱动真实 iPhone/iPad：读取屏幕、点击、滑动、输入、启动应用、批量执行（单次最多 20 步）。iOS 27+ 原生控制无需在手机装任何东西；iOS 17–26 经 WebDriverAgent（免费 Apple ID 签名并自动续签）。支持 USB/Wi-Fi、多设备并行实例、无人值守自恢复、浏览器实时控制页，向导式配对与 Claude Code/Codex 注册。面向想让 AI agent 操作真实苹果设备的用户。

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

- 18 个 MCP 工具，iphone_batch 单次最多 20 步
- iOS 27+ 原生控制，无需 Xcode、付费开发者账号或越狱
- USB/Wi-Fi 切换，多设备多 agent 并行
- 人保持掌控：支付/删除/发送需人工批准，可暂停接管

## 适用场景

- 让 Claude Code/Codex 等 agent 代为操作真实 iPhone 完成任务
- 无人值守的设备自动化并配 Telegram/Bark 告警
- 多设备并行给多个 agent 分配任务
- 通过浏览器 60fps 控制页远程查看与操控手机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L37: - **Built for agents.** There are 18 MCP tools. Elements can be tapped by their text, and typed text is read back t
> L59:  Architecture: AI clients use iphone-control mcp over stdio, and the optional control page serves browsers and remo

## 星数曲线

```mermaid
xychart-beta
    title "Derrors/iphone-control 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 28 --> 863
    line [97, 126, 174, 194, 202, 214, 222, 339, 447, 488, 552, 564, 575, 588, 596, 607, 611, 637, 649, 683, 698, 714, 735, 761, 775, 789, 794]
```

2026-11-28 97 → 2026-12-27 794（+697）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `abb65553996a` · [字段定义](../../DATASET.md)*
