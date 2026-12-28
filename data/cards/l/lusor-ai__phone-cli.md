# lusor-ai/phone-cli

⭐ 42 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lusor-ai/phone-cli) · 组织维护

**让 AI agent 用 CLI/MCP 控制真实 iPhone 与 Android 手机**

phone-cli 提供单一命令行工具和 stdio MCP server，用于控制真实 iPhone（iOS 27+）、Android 手机、模拟器及可选的云手机。核心机制包括：读取 iOS/Android 无障碍树并生成 e0..eN 元素引用与单调 seq 序号以防陈旧引用、原生 HID 触摸与键盘输入、Safari/WebView 的 WebKit Inspector 与 CDP 桥接、会话录制与离线分析（场景变化检测、可选本地 tesseract OCR 与 Whisper 转录）。本地模式无需账号、模型 API key，无遥测；--cloud 需 Lusor Cloud 账号。面向让编码 agent 操作手机的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个扁平 CLI 命令与 16 个 MCP 工具名，支持 compact/markdown/json 输出
- 内置无障碍树读取与 { ref, seq } 代际引用，带 StaleRefError 防陈旧引用机制
- phone skill install 为 Claude Code/Codex/Cursor 等 agent 客户端安装技能文件
- 会话录制（steps.json、PNG 关键帧、可选 mp4/wav）与纯 Rust 场景变化/卡死循环检测

## 适用场景

- 让 Claude Code、Cursor 等 agent 通过 MCP 工具操作真实手机完成自动化任务
- 无 Xcode 环境下从命令行控制 iOS 27+ 真机并读取屏幕
- 录制手机操作会话并离线分析场景变化与卡死循环

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: `phone-cli` gives coding agents a single command-line tool and stdio MCP server for real iPhones, Android phones, em
> L65: `phone mcp` starts a stdio JSON-RPC 2.0 MCP server locally, or against Lusor Cloud phones when you pass `--cloud`. 

## 星数曲线

```mermaid
xychart-beta
    title "lusor-ai/phone-cli 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 17 --> 44
    line [19, 42]
```

2026-12-27 19 → 2026-12-28 42（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `946def6a2212` · [字段定义](../../DATASET.md)*
