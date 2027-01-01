# lusor-ai/phone-cli

⭐ 507 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lusor-ai/phone-cli) · 组织维护 · 中文 README

**让 coding agent 通过 CLI/MCP 控制真实 iPhone 与 Android 的工具**

phone-cli 为 coding agent 提供单一命令行工具与 MCP 服务器（stdio 及回环 Streamable HTTP），用于控制真实 iPhone（iOS 27+，无需 Xcode）、Android 手机、模拟器及可选云手机。本地模式无需账号、无需模型 API key、无遥测。提供 28 个扁平 CLI 命令、16 个 MCP 工具、多 agent 并发设备租约机制、可选本地 ONNX OCR/UI 检测混合视觉读取、Set-of-Mark 叠加，以及 macOS 桌面控制。npm 提供预编译二进制（macOS/Linux），Windows 及部分 Linux 需 Rust 源码构建。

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

- 单二进制直控 iOS 27+ 无障碍树与 HID 输入，无需 Xcode
- MCP 服务器支持 stdio 与回环 Streamable HTTP，带设备租约并发控制
- 可选纯本地混合视觉：ONNX OCR + tesseract + 纯 Rust UI 检测器
- 支持 USB/Wi-Fi ADB、Wireless Debugging SPAKE2 配对、macOS 桌面控制

## 适用场景

- 让 Claude Code、Cursor、Codex 等 agent 操作真实手机完成自动化任务
- 在终端直接截图、读取 UI 树、点击滑动控制 iOS/Android 设备
- 多 agent 环境下通过租约机制共享设备避免冲突

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: `phone-cli` gives coding agents a single command-line tool and MCP server (stdio and loopback Streamable HTTP) for 
> L45: `phone-cli` `v0.7.3` on github.com/lusor-ai/phone-cli ships all 28 flat CLI commands, `--format <compact|markdown|j

## 星数曲线

```mermaid
xychart-beta
    title "lusor-ai/phone-cli 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 555
    line [19, 42, 161, 327, 507]
```

2026-12-27 19 → 2027-01-01 507（+488）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f69487ae3b98` · [字段定义](../../DATASET.md)*
