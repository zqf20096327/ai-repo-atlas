# HyunSeob/iphone-cli

⭐ 224 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/HyunSeob/iphone-cli) · [官网](https://hyunseob.github.io/iphone-cli/) · 个人维护

**让 AI agent 通过无障碍树操控真实 iPhone 的 Rust CLI**

单二进制 Rust 工具（macOS/Windows 主机），通过 USB/Wi-Fi 连接真实 iPhone（iOS 27+），读取结构化无障碍树并执行点按、滑动、输入、录屏、日志采集等操作，无需 Xcode、签名或手机装 app。提供 CLI、内嵌 QuickJS 多步脚本引擎和 MCP server（iph mcp），并定义 done/not_sent/unknown 安全结果契约，面向想让 Claude Code/Codex 等 agent 操作手机的场景。限制：不支持模拟器、Android、Linux 主机及 iOS 26 及更早版本的输入。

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

- 读取结构化无障碍树而非截图，支持一次调用完成多步流程（内嵌 QuickJS）
- 提供 MCP server（iph mcp）供 AI agent 调用
- 无需 Xcode/WebDriverAgent/代码签名，100% Rust 单二进制（macOS 与 Windows）
- iph setup/doctor 引导配对、开发者模式等首次设置检查

## 适用场景

- 让 Claude Code 或 Codex 通过终端操作真实 iPhone 完成应用自动化
- 在 Windows 主机上无 Xcode 地驱动 iOS 设备测试流程
- 读取屏幕元素并批量执行 JSON 脚本化的多步 UI 操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Let AI agents read and operate any app on a real iPhone — straight from your terminal.**
> L16: - **Agent-ready** — CLI + MCP server (`iph mcp`) + safety-first outcomes (`done` / `not_sent` / `unknown`)
> L55: - **Choose `iphone-cli` (`iph`)** when you want Claude Code, Codex, or another AI agent to operate a **real iPhone 

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/iphone-cli 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 30 --> 239
    line [47, 59, 104, 109, 115, 116, 119, 136, 147, 148, 153, 156, 160, 161, 162, 166, 169, 199, 206, 209, 213, 216, 222]
```

2026-11-17 47 → 2026-12-16 222（+175）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d15b6f0022a6` · [字段定义](../../DATASET.md)*
