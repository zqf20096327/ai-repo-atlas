# HyunSeob/iphone-cli

⭐ 321 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/HyunSeob/iphone-cli) · [官网](https://hyunseob.github.io/iphone-cli/) · 个人维护

**让 AI agent 通过 accessibility tree 读取并操作真实 iPhone 的 CLI/MCP 工具**

单二进制 Rust 工具（macOS/Windows 主机），通过 USB/Wi-Fi 连接 iOS 27+ 真机，直接对接 Apple 开发者服务读取 accessibility tree 并执行点击、滑动、输入、截屏、录屏等操作，无需 Xcode、签名、WebDriverAgent 或在手机上安装应用。内置 QuickJS 引擎支持 `iph script` 多步脚本，并提供 `iph mcp` MCP server 供 Claude Code、Codex 等 AI agent 调用，输出统一的安全结果约定（done/pending/not_sent/unknown）。每条命令输出 JSON，附带 `iph setup`/`iph doctor` 检查引导。限制：不支持模拟器、Android、Linux 主机及单屏手机横屏，触控依赖 iOS 27 的 screen-sharing 服务。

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

- 读取结构化 accessibility tree 而非截图，多步流程可一次调用完成（内置 QuickJS）
- 提供 MCP server（`iph mcp`）供 AI agent 调用
- 单原生二进制，无需 Python/Node/Appium 运行时，支持 macOS 与 Windows 主机
- 统一安全结果约定：done/pending/not_sent/unknown

## 适用场景

- 让 Claude Code/Codex 等 AI agent 操作真实 iPhone 完成多步 UI 流程
- 在 Windows 主机或 EU 地区自动化真机操作（无 iPhone Mirroring 场景）
- 对真机做界面元素读取、自动化点击与回归脚本录制

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Let AI agents read and operate any app on a real iPhone — straight from your terminal.**
> L16: - **Agent-ready** — CLI + MCP server (`iph mcp`) + safety-first outcomes (`done` / `pending` / `not_sent` / `unknow
> L37: |Device|A real iPhone, **iOS 27 or later** (verified across multiple iPhone models on iOS 27.0.1–27.2.1; see Tested

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/iphone-cli 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 137 --> 337
    line [153, 156, 160, 161, 162, 166, 169, 199, 206, 209, 213, 216, 222, 224, 228, 233, 237, 240, 243, 250, 290, 303, 309, 312, 321]
```

2026-12-01 153 → 2026-12-31 321（+168）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `89944549218c` · [字段定义](../../DATASET.md)*
