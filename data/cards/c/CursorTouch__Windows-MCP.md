# CursorTouch/Windows-MCP

⭐ 13,224 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/CursorTouch/Windows-MCP) · 组织维护 · 中文 README

**让 AI agent 操作 Windows 的 MCP 服务器：文件、应用、UI 自动化**

连接 LLM 与 Windows 操作系统的 MCP 服务器，提供文件导航、应用控制、UI 交互、QA 测试等工具。不依赖传统计算机视觉或微调模型，配合任意 LLM 使用，视觉能力可选。支持键盘/鼠标操作与窗口/UI 状态捕获，提供浏览器 DOM 模式（Chrome、Edge、Firefox 等）。需 Windows 10/11 与 Python 3.14+，可经 uvx 从 PyPI 运行，或作为登录后台任务安装；提供 Claude Desktop、Claude Code、Gemini CLI、Codex 等多种客户端的接入配置。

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

- 提供键盘/鼠标操作、窗口/UI 状态捕获等 UI 自动化工具集
- 不依赖传统 CV 技术或特定微调模型，配合任意 LLM 使用，视觉可选
- use_dom=True 模式过滤浏览器 UI 元素，支持 Chrome/Edge/Firefox 等 7 款浏览器
- 支持 SSE 与 streamable-http 传输，可注册为登录时自启动的计划任务

## 适用场景

- 让 Claude Desktop 或 Codex 等 MCP 客户端通过自然语言操作 Windows 应用
- 在 Windows 上自动化执行文件导航、应用控制与 UI 交互任务
- 浏览器页面的自动化操作与 QA 测试

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: **Windows-MCP** is a lightweight, open-source project that enables seamless integration between AI agents and the W
> L52: - **Use Any LLM (Vision Optional)**
> L31: - Windows-MCP is now available on PyPI (thus supports `uvx windows-mcp`)

## 星数曲线

```mermaid
xychart-beta
    title "CursorTouch/Windows-MCP 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 12075 --> 13328
    line [12179, 12224, 12262, 12297, 12358, 12415, 12451, 12494, 12521, 12543, 12584, 12705, 12773, 12809, 12842, 12883, 12944, 12973, 13027, 13065, 13082, 13109, 13131, 13151, 13176, 13206, 13224]
```

2026-11-27 12,179 → 2026-12-26 13,224（+1,045）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `6b0ac6e61e75` · [字段定义](../../DATASET.md)*
