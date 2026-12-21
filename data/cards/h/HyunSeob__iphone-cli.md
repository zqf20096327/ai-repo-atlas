# HyunSeob/iphone-cli

⭐ 240 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/HyunSeob/iphone-cli) · [官网](https://hyunseob.github.io/iphone-cli/) · 个人维护 · 中文 README

**让 AI agent 通过无障碍树读取并操作真实 iPhone 的 CLI/MCP 工具**

用 Rust 编写的单二进制 CLI（`iph`），通过 USB/Wi-Fi 连接真实 iPhone（iOS 27+），读取屏幕无障碍树并执行点按、滑动、输入、启动应用、截屏录屏等操作。提供 MCP server（`iph mcp`）供 Claude Code、Codex 等 agent 调用，内置 QuickJS 引擎支持多步脚本，每步返回 done/pending/not_sent/unknown 的安全结果契约。无需 Xcode、WebDriverAgent 或代码签名；主机支持 macOS 与 Windows 10/11。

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

- 读取结构化无障碍树而非截图，单次调用执行多步流程（内置 QuickJS）
- 提供 MCP server（iph mcp）与安全结果契约（done/pending/not_sent/unknown）
- 无需 Xcode、WebDriverAgent 或手机端安装应用，支持 macOS 与 Windows 主机
- iph setup/doctor 提供配对、开发者模式、输入等逐项检查

## 适用场景

- 让 Claude Code 等 AI agent 代为操作真实 iPhone 上的应用
- 在 Windows 主机上做无 Xcode 签名的 iOS 真机自动化
- 通过脚本批量执行多步 UI 流程并录屏存档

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
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 104 --> 252
    line [116, 119, 136, 147, 148, 153, 156, 160, 161, 162, 166, 169, 199, 206, 209, 213, 216, 222, 224, 228, 233, 237, 240]
```

2026-11-22 116 → 2026-12-21 240（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eb6af39cc5a7` · [字段定义](../../DATASET.md)*
