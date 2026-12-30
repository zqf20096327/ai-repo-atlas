# lusor-ai/phone-cli

⭐ 161 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/lusor-ai/phone-cli) · 组织维护

**给 coding agent 的手机控制 CLI 与 MCP 服务器**

单一命令行工具加 stdio MCP 服务器，让 AI agent 通过 20 个扁平命令与 16 个 MCP 工具控制真实 iPhone（iOS 27+）、Android 设备、模拟器及可选云手机。核心机制：直接读取 iOS/Android 无障碍树、原生 HID 输入、代际 {ref,seq} 快照引用、内置 4 个 agent 技能文件并支持自动检测安装到多种 agent 目录。本地模式无需账号、无模型 API key、无遥测；可选 --cloud 接 Lusor 云手机。macOS/Linux x64 提供 npm 预编译二进制，Windows 与 Linux arm64 需用 Rust 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个 CLI 命令与 16 个 MCP 工具名覆盖 tap/type/swipe/screenshot/browser 等
- iOS 27+ 无障碍树原生读取，无需 Xcode、WebDriverAgent 或开发者签名
- phone skill install 自动检测 .claude/.codex/.cursor/.gemini 等 agent 目录安装技能
- 支持 Android TV、Fire TV、Wear OS 及 vphone-cli 3.x 虚拟苹果设备

## 适用场景

- 让 Claude Code/Cursor 等 coding agent 直接操作我的 iPhone 或 Android
- 无人值守或并行运行真实 App Store/Play Store 应用的自动化任务
- 通过 CLI 检查手机上 Safari/Chrome/WebView 页面并执行浏览器操作

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: `phone-cli` gives coding agents a single command-line tool and stdio MCP server for real iPhones, Android phones, e
> L73: Paste this prompt into Claude Code, Codex, Cursor, Gemini CLI, OpenClaw, Hermes, or Pi:

## 星数曲线

```mermaid
xychart-beta
    title "lusor-ai/phone-cli 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 5 --> 175
    line [19, 42, 161]
```

2026-12-27 19 → 2026-12-30 161（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `62d92ffc80b7` · [字段定义](../../DATASET.md)*
