# Derrors/iphone-control

⭐ 575 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Derrors/iphone-control) · [官网](https://derrors.github.io/iphone-control/en/) · 个人维护 · 中文 README

**让 AI agent 通过 USB/Wi-Fi 控制真实 iPhone/iPad 的 MCP 服务器**

单个 Rust 二进制，在 Linux/macOS 上为 AI agent 提供对真实 iPhone/iPad 的控制：守护进程经 USB 或 Wi-Fi 持有设备并提供 18 个 MCP 工具（截图、点按、滑动、文本输入、元素树读取、批量操作），支持多设备并行实例与无人值守自恢复。iOS 27+ 走系统无障碍+HID 原生控制路线，无需在手机安装任何东西；iOS 17–26 需用 Apple ID 签名 WebDriverAgent。附带可选浏览器控制页（约 60 fps 实时画面）用于下发与中途干预任务，支付/删除等操作需人工确认。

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

- 单二进制提供 18 个 MCP 工具与最多 20 步的批量操作
- iOS 27+ 原生控制：无需 Xcode、付费开发者账号、越狱或手机端 Apple ID
- USB/Wi-Fi 双通道，命名实例支持多 agent 并行控制多设备
- 人工管控：暂停/接管/中途指令（task say），敏感操作需人工批准

## 适用场景

- 让 Claude Code 或 Codex 直接操作备用 iPhone 完成设置、查邮件等任务
- 在 Linux 机器上搭建多台 iOS 真机的并行 agent 控制农场
- QA 场景下用 Web Inspector 检查手机页面并截图
- 通过浏览器控制页观看手机实时画面并给运行中的 agent 发指令

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L35: iphone-control gives AI agents direct, reliable control over real iPhones and iPads in **one Rust binary** on Linux
> L41: |**Device control** (core)|A long-running daemon owns the phone over USB or Wi-Fi and serves the MCP tools; recover
> L42: |**Access**|AI clients on this machine connect over stdio; other machines over HTTP MCP (`/mcp`) or `mcp --url`|Loc

## 星数曲线

```mermaid
xychart-beta
    title "Derrors/iphone-control 星数(近 23 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 0 --> 628
    line [40, 41, 42, 44, 45, 52, 53, 57, 90, 91, 97, 126, 174, 194, 202, 214, 222, 339, 447, 488, 552, 564, 575]
```

2026-11-14 40 → 2026-12-13 575（+535）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `28cb9fda4fb1` · [字段定义](../../DATASET.md)*
