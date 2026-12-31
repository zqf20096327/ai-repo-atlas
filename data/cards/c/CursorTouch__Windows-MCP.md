# CursorTouch/Windows-MCP

⭐ 13,360 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/CursorTouch/Windows-MCP) · 组织维护

**让 AI agent 操控 Windows 系统的 MCP 服务器**

一个 MCP 服务器，在 LLM 与 Windows 操作系统之间搭桥，供 AI agent 执行文件导航、应用控制、UI 交互、QA 测试等任务。不依赖传统计算机视觉或特定微调模型，可配合任意 LLM 使用，视觉能力可选。提供键盘/鼠标操作、窗口与 UI 状态捕获工具集，含面向浏览器自动化的 DOM 模式（支持 Chrome/Edge/Firefox 等）。可注册为登录后台任务，给出在 Claude Desktop、Gemini CLI、Codex 等多个客户端中的配置方式；要求 Windows 10/11 与 Python 3.14+。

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

- 通过 MCP 协议向 AI agent 暴露 Windows UI 自动化工具集
- 可配合任意 LLM，不依赖视觉模型或 CV 技术
- DOM 模式浏览器自动化，支持 Chrome/Edge/Firefox/Brave 等
- 支持 uvx 从 PyPI 直接运行与登录时后台任务安装

## 适用场景

- 让 Claude Desktop 等 MCP 客户端代为操作 Windows 应用与文件
- 用 AI agent 做 Windows 应用的 QA 测试
- 自动化浏览器页面操作

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: **Windows-MCP** is a lightweight, open-source project that enables seamless integration between AI agents and the W
> L52: - **Use Any LLM (Vision Optional)**

## 星数曲线

```mermaid
xychart-beta
    title "CursorTouch/Windows-MCP 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 12258 --> 13460
    line [12358, 12415, 12451, 12494, 12521, 12543, 12584, 12705, 12773, 12809, 12842, 12883, 12944, 12973, 13027, 13065, 13082, 13109, 13131, 13151, 13176, 13206, 13224, 13250, 13270, 13331, 13360]
```

2026-12-02 12,358 → 2026-12-31 13,360（+1,002）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `b9e8ac28c40c` · [字段定义](../../DATASET.md)*
