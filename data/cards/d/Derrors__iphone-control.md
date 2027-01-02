# Derrors/iphone-control

⭐ 856 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Derrors/iphone-control) · [官网](https://derrors.github.io/iphone-control/en/) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 控制 USB/Wi-Fi 连接的真机 iPhone/iPad**

单个 Rust 二进制，作为 MCP server 向 AI 客户端（如 Claude Code、Codex）提供 19 个工具，用于点击、滑动、输入、启动应用等真机操作，支持批量执行最多 20 步。iOS 27+ 原生控制无需在手机上安装任何东西，iOS 17–26 经由免费 Apple ID 签名的 WebDriverAgent。提供浏览器控制页（约 60 fps 实时画面）、人工接管与支付/删除/发送前的审批机制，可无人值守自动恢复连接，支持多设备并行实例。Windows 11 为实验性支持。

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

- 19 个 MCP 工具，含按文本点选元素与 iphone_batch 最多 20 步批量执行
- iOS 27+ 手机端零安装，USB 转 Wi-Fi 后同一 MCP 会话继续
- 人工审批机制：支付/删除/发送前等待用户确认
- 无人值守自恢复（重插/重启/断连）与 Telegram/Bark 告警、doctor 健康检查

## 适用场景

- 让 Claude Code 操作真实 iPhone 完成设置、查地图等任务
- 多设备并行给多个 agent 分配各自的手机实例
- 无人值守自动化任务并在需要时通过 Telegram 接管

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L37: - **Built for agents.** There are 19 MCP tools. Elements can be tapped by their text, and typed text is read back t
> L59:  Architecture: AI clients use iphone-control mcp over stdio, and the optional control page serves browsers and remo
> L103: - **Claude Code plugin:** `/plugin install iphone-control --marketplace Derrors/iphone-control`. It installs the b

## 星数曲线

```mermaid
xychart-beta
    title "Derrors/iphone-control 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 138 --> 911
    line [202, 214, 222, 339, 447, 488, 552, 564, 575, 588, 596, 607, 611, 637, 649, 683, 698, 714, 735, 761, 775, 789, 794, 802, 840, 847, 847]
```

2026-12-03 202 → 2027-01-02 847（+645）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b5bd184ee6fe` · [字段定义](../../DATASET.md)*
