# Derrors/iphone-control

⭐ 222 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Derrors/iphone-control) · [官网](https://derrors.github.io/iphone-control/en/) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 工具操控 USB 连接的 iPhone/iPad**

以单一 Rust 二进制运行的后台守护进程，通过 USB 驱动真实 iPhone/iPad，并把控制能力以 MCP 工具（18 个默认 + 6 个可选开发者工具）暴露给本机或远程的 AI 客户端。按 iOS 版本分两条路径：iOS 27+ 走系统无障碍/HID 原生控制，无需在手机上安装任何东西；iOS 17–26 需用免费 Apple ID 签名安装 WebDriverAgent 并在 7 天内重签。提供可选浏览器控制页实时观看屏幕，支持断连恢复、多设备切换、危险操作人工确认与 Telegram/Bark 通知，面向想在 Linux/macOS 上让 AI agent 自动化操作 iPhone 的用户。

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

- 18 个默认 MCP 工具覆盖截图、点击、滑动、输入、应用管理与元素树读取
- iOS 27+ 原生控制路径无需 Apple ID、签名或越狱
- 断连/重启自动恢复，支付删除等操作需人工确认且 agent 不能自批
- 可选浏览器控制页提供约 60 fps 实时画面与任务分发

## 适用场景

- 让 Claude Code/Codex 等客户端自然语言操控手机上的应用
- 无人值守的 iPhone 自动化任务并保留人工接管入口
- 在 Linux 上远程通过 HTTP MCP 操控另一台机器连接的手机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33: iphone-control does it all in **one Rust binary** on Linux or macOS, built on idevice, Impactor and WebDriverAgent.
> L40: |**Access**|AI clients on this machine connect over stdio; other machines over HTTP MCP (`/mcp`) or `mcp --url`|Loc
> L122: |Tool|Description|

## 星数曲线

```mermaid
xychart-beta
    title "Derrors/iphone-control 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 16 --> 240
    line [34, 37, 39, 40, 41, 42, 44, 45, 52, 53, 57, 90, 91, 97, 126, 174, 194, 202, 214, 222]
```

2026-11-08 34 → 2026-12-05 222（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7ef8d442346e` · [字段定义](../../DATASET.md)*
