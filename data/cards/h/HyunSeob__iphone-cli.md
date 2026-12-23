# HyunSeob/iphone-cli

⭐ 243 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/HyunSeob/iphone-cli) · [官网](https://hyunseob.github.io/iphone-cli/) · 个人维护

**让 AI agent 通过无障碍树操控真实 iPhone 的 CLI/MCP 工具**

以 Rust 编写的单一二进制 CLI（iph），通过 USB/Wi-Fi 连接真实 iPhone（iOS 27+），直接读取 Apple 的无障碍树与输入服务，支持读屏、点击、滑动、键入、截屏录屏、多步脚本（内置 QuickJS）等操作，无需 Xcode、签名或 WebDriverAgent。提供 MCP server（iph mcp）供 Claude Code、Codex 等 AI agent 以工具形式调用，并定义 done/pending/not_sent/unknown 安全输出契约。安装脚本或 cargo 均可；Linux 主机与模拟器不在支持范围。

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

- 通过 accessibility tree 读取结构化 UI 元素并执行多步操作
- 提供 MCP server（iph mcp）与 CLI 双接入方式供 AI agent 使用
- 单二进制（macOS/Windows），无需 Python/Node/Appium 运行时
- 内置 QuickJS 引擎支持多步脚本与安全结果契约

## 适用场景

- 让 Claude Code 等 AI agent 代为操作真实 iPhone 上的应用
- 在 Windows 主机或欧盟地区对 iPhone 做 UI 自动化
- 无 Xcode 签名环境下读取屏幕元素与执行点击/滑动/键入

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Let AI agents read and operate any app on a real iPhone — straight from your terminal.**
> L16: - **Agent-ready** — CLI + MCP server (`iph mcp`) + safety-first outcomes (`done` / `pending` / `not_sent` / `unknow
> L55: - **Choose `iphone-cli` (`iph`)** when you want Claude Code, Codex, or another AI agent to operate a **real iPhone 

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/iphone-cli 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 107 --> 255
    line [119, 136, 147, 148, 153, 156, 160, 161, 162, 166, 169, 199, 206, 209, 213, 216, 222, 224, 228, 233, 237, 240, 243]
```

2026-11-24 119 → 2026-12-23 243（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a7a4205c1ba8` · [字段定义](../../DATASET.md)*
