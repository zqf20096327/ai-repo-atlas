# HyunSeob/iphone-cli

⭐ 199 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/HyunSeob/iphone-cli) · [官网](https://hyunseob.github.io/iphone-cli/) · 个人维护

**用 AI 代理（Claude/Cursor）通过 MCP 控制和自动化 iPhone 的 CLI 工具**

iphone-cli (`iph`) 是一个命令行工具和 MCP 服务器，使 AI 代理（如 Claude Code 和 Cursor）能够通过 USB 或 Wi-Fi 读取并与真实 iPhone 交互。它以结构化 JSON 形式暴露 UI 层级、截图和设备日志，并提供点击、滑动、输入和截屏等操作，使代理能够通过 MCP 协议自动执行设备上的任务。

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

- 通过 MCP 服务器向 AI 代理暴露 iPhone 设备控制
- 提供用于点击、滑动、输入文本和截屏的命令行命令
- 以 JSON 格式读取屏幕元素以供代理解析
- 通过 cargo 安装或下载预编译二进制文件运行

## 适用场景

- 让 Claude Code 通过自然语言指令在 iPhone 上自动执行 UI 流程
- 使用基于 MCP 的 AI 代理自动执行 iOS 应用测试工作流
- 将设备交互捕获为代理可处理的屏幕截图和日志数据

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L57: - **Choose `iphone-cli` (`iph`)** when you want Claude Code, Codex, or another AI agent to operate a **real iPhone 
> L348: claude mcp add iph -- iph mcp          # Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "HyunSeob/iphone-cli 星数(近 20 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 8 --> 216
    line [25, 47, 59, 104, 109, 115, 116, 119, 136, 147, 148, 153, 156, 160, 161, 162, 166, 169, 199, 199]
```

2026-11-15 25 → 2026-12-11 199（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 low · 依据 README sha `9eb13ee349a9` · [字段定义](../../DATASET.md)*
