# HyunSeob/iphone-cli

⭐ 303 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/HyunSeob/iphone-cli) · [官网](https://hyunseob.github.io/iphone-cli/) · 个人维护

**让 AI agent 通过辅助功能树操控真机 iPhone 的 CLI/MCP 工具**

用 Rust 编写的单二进制 CLI（iph），通过 USB/Wi-Fi 连接真实 iPhone，直接读取 Apple 的辅助功能与 HID 服务，输出结构化屏幕元素 JSON，并支持点击、滑动、输入文字、启动应用、截屏录屏等操作。提供 MCP server（iph mcp）供 AI agent 调用，内置 QuickJS 引擎执行多步脚本，操作返回 done/pending/not_sent/unknown 结果约定。无需 Xcode、WebDriverAgent、签名或向手机安装应用；要求 iOS 27+ 真机，主机支持 macOS 与 Windows。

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

- 读取辅助功能树而非截图，单次调用内用 QuickJS 执行多步操作流
- 内置 MCP server（iph mcp），操作结果遵循 done/pending/not_sent/unknown 约定
- 单二进制安装（macOS 通用二进制与 Windows zip），无需 Python/Node/Appium 运行时
- 支持 USB、同局域网 Wi-Fi 及 Tailscale 等 VPN 的 RemotePairing 连接

## 适用场景

- 让 Claude Code、Codex 等 AI agent 在终端操控真实 iPhone 上的应用
- 为移动端自动化测试读取结构化 UI 元素并执行操作流
- 在 Windows 主机或 EU 地区实现无 Xcode 的 iPhone 自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: - **Agent-ready** — CLI + MCP server (`iph mcp`) + safety-first outcomes (`done` / `pending` / `not_sent` / `unknow
> L37: |Device|A real iPhone, **iOS 27 or later** (verified across multiple iPhone models on iOS 27.0.1–27.2.1; see Tested
> L55: - **Choose `iphone-cli` (`iph`)** when you want Claude Code, Codex, or another AI agent to operate a **real iPhone 

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/iphone-cli 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 133 --> 318
    line [148, 153, 156, 160, 161, 162, 166, 169, 199, 206, 209, 213, 216, 222, 224, 228, 233, 237, 240, 243, 250, 290, 303]
```

2026-11-27 148 → 2026-12-26 303（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `950b789efa41` · [字段定义](../../DATASET.md)*
