# CursorTouch/Windows-MCP

⭐ 13,176 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/CursorTouch/Windows-MCP) · 组织维护

**让 AI agent 通过 MCP 控制Windows 系统的服务器**

轻量开源的 MCP 服务器，在 LLM 与 Windows 操作系统之间提供桥接，使接入的 agent 可执行文件导航、应用控制、UI 交互、QA 测试等任务。工具集覆盖键盘鼠标操作、窗口/UI 状态捕获，提供面向浏览器自动化的 DOM 模式（支持 Chrome/Edge/Firefox 等浏览器）。不依赖传统计算机视觉技术或特定微调模型，可配合任意 LLM 使用。以 PyPI 包分发，支持 uvx 直接运行、登录时后台任务，README 给出在 Claude Desktop、Perplexity Desktop、Gemini CLI、Qwen Code、Codex、Claude Code 等客户端中的配置方法。仅支持 Windows 10/11 与 Python 3.14+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 协议向客户端暴露 Windows UI 自动化工具（键鼠操作、窗口/UI 状态捕获）
- 可配合任意 LLM，不依赖传统计算机视觉或微调模型
- DOM 模式过滤浏览器 UI 元素，支持 Chrome/Edge/Firefox/Brave 等浏览器
- 支持 uvx 运行、登录时计划任务后台运行与多种 MCP 客户端配置

## 适用场景

- 让 Claude Desktop 等 MCP 客户端代为操作 Windows 应用与文件
- 用 LLM agent 做 Windows 应用的 QA 测试与 UI 自动化
- 通过 DOM 模式做网页内容的自动化操作

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: **Windows-MCP** is a lightweight, open-source project that enables seamless integration between AI agents and the W
> L52: - **Use Any LLM (Vision Optional)**
> L70: ## 🛠️Installation

## 星数曲线

```mermaid
xychart-beta
    title "CursorTouch/Windows-MCP 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 11950 --> 13287
    line [12061, 12138, 12179, 12224, 12262, 12297, 12358, 12415, 12451, 12494, 12521, 12543, 12584, 12705, 12773, 12809, 12842, 12883, 12944, 12973, 13027, 13065, 13082, 13109, 13131, 13151, 13176]
```

2026-11-25 12,061 → 2026-12-24 13,176（+1,115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `cc20ad441b43` · [字段定义](../../DATASET.md)*
