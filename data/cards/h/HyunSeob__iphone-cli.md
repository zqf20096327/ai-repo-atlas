# HyunSeob/iphone-cli

⭐ 325 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/HyunSeob/iphone-cli) · [官网](https://hyunseob.github.io/iphone-cli/) · 个人维护

**让 AI agent 通过辅助功能树读取并操作真实 iPhone 的 CLI**

Rust 编写的单二进制 CLI（`iph`），通过 USB/Wi-Fi 连接真实 iPhone（iOS 27+），直接对接 Apple 开发者服务读取辅助功能树并执行点击、滑动、输入等操作，无需 Xcode、签名或 WebDriverAgent。提供 MCP server（`iph mcp`）供 Claude Code、Codex 等 AI agent 调用，内置 QuickJS 引擎支持多步脚本（`iph script`），命令输出 JSON 并带 done/pending/not_sent/unknown 安全结果约定。宿主支持 macOS 与 Windows 10/11；不支持模拟器、Android、Linux。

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

- 读取结构化辅助功能树（非截图 OCR），单次调用执行多步流程（内置 QuickJS）
- 提供 CLI + MCP server，带 done/pending/not_sent/unknown 安全结果输出
- 单原生二进制（macOS/Windows），无需 Python/Node/Appium/Xcode 签名
- 支持 USB、同局域网 Wi-Fi 及 Tailscale VPN（RemotePairing）连接

## 适用场景

- 让 Claude Code 等 AI agent 通过终端自动操作真实 iPhone 上的应用
- 在 Windows 主机或欧盟地区做 iOS 设备自动化
- 通过 JSON 批处理与脚本执行多步 UI 自动化流程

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
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 140 --> 341
    line [156, 160, 161, 162, 166, 169, 199, 206, 209, 213, 216, 222, 224, 228, 233, 237, 240, 243, 250, 290, 303, 309, 312, 321, 325]
```

2026-12-02 156 → 2027-01-01 325（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `88b75d2a24be` · [字段定义](../../DATASET.md)*
