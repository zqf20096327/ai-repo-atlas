# HyunSeob/iphone-cli

⭐ 228 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/HyunSeob/iphone-cli) · [官网](https://hyunseob.github.io/iphone-cli/) · 个人维护

**让 AI agent 通过无障碍树读取并操作真实 iPhone 的 CLI/MCP 工具**

Rust 编写的单文件 CLI（iph），通过 USB/Wi-Fi/VPN 连接真实 iPhone，直接访问 Apple 的 accessibility 与 HID 服务，无需 Xcode、签名或 WebDriverAgent。提供读屏（结构化 JSON）、点击/滑动/捏合/输入文本、截屏录屏、启动应用、读取系统日志等命令，内嵌 QuickJS 引擎支持多步脚本（iph script）与批量执行（iph batch），并内置 MCP server（iph mcp）供 Claude Code、Codex 等 agent 调用。主机支持 macOS 与 Windows，设备要求 iOS 27+；命令输出统一 JSON 并带 done/pending/not_sent/unknown 安全结果约定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 accessibility tree 读取结构化 UI 元素，不依赖截图与 OCR
- 内置 MCP server（iph mcp）供 AI agent 调用，命令输出 JSON
- 内嵌 QuickJS 引擎支持一次调用执行多步操作流（iph script/batch）
- 单原生二进制（macOS/Windows），无需 Python、Node.js 或 Appium 运行时

## 适用场景

- 让 Claude Code/Codex 等 agent 在终端中操作真实 iPhone 完成多步任务
- 在无 Xcode 的 Windows 主机上自动化 iOS 设备测试流程
- 通过脚本批量执行 App 的 UI 操作并录制屏幕/采集日志

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Let AI agents read and operate any app on a real iPhone — straight from your terminal.**
> L16: - **Agent-ready** — CLI + MCP server (`iph mcp`) + safety-first outcomes (`done` / `pending` / `not_sent` / `unknow
> L158: |`iph mcp [--tools a,b]`|MCP server on stdio|

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/iphone-cli 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 92 --> 240
    line [104, 109, 115, 116, 119, 136, 147, 148, 153, 156, 160, 161, 162, 166, 169, 199, 206, 209, 213, 216, 222, 224, 228]
```

2026-11-19 104 → 2026-12-18 228（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5b5dda559994` · [字段定义](../../DATASET.md)*
