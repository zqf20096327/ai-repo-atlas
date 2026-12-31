# Derrors/iphone-control

⭐ 840 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Derrors/iphone-control) · [官网](https://derrors.github.io/iphone-control/en/) · 个人维护 · 中文 README

**给 AI 代理提供 USB/Wi-Fi 控制真机 iPhone/iPad 的 MCP 服务器**

单个 Rust 二进制，以 MCP 服务器形式把 iPhone/iPad 的原生控制能力接入 AI 客户端：提供 18 个工具（截图、读取元素、点击、输入、启动应用、批量 20 步等），支持多设备并行实例、USB/Wi-Fi 切换与无人值守自恢复。iOS 27+ 通过辅助功能服务与 HID 原生控制，无需在手机装东西；iOS 17-26 经由免费 Apple ID 签名的 WebDriverAgent。含人工接管/审批机制、浏览器控制页（约 60 fps）与 Telegram/Bark 告警。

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
- iOS 27+ 原生控制，手机端无需安装任何东西
- USB/Wi-Fi 切换与重插、重启后自恢复，可无人值守
- 人工审批机制：支付/删除/发送前需用户确认

## 适用场景

- 让 Claude Code 或 Codex 代理操作真实 iPhone 完成设置、查询等任务
- 无人值守场景下远程驱动多台 iOS 设备并行执行流程
- 通过浏览器实时查看并接管手机屏幕，中途纠正代理行为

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 108 --> 906
    line [174, 194, 202, 214, 222, 339, 447, 488, 552, 564, 575, 588, 596, 607, 611, 637, 649, 683, 698, 714, 735, 761, 775, 789, 794, 802, 840]
```

2026-12-01 174 → 2026-12-31 840（+666）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `747f9948ccc2` · [字段定义](../../DATASET.md)*
