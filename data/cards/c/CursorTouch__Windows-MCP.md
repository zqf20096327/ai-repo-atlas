# CursorTouch/Windows-MCP

⭐ 13,206 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/CursorTouch/Windows-MCP) · 组织维护

**让 AI Agent 通过 MCP 控制与操作 Windows 系统**

一个连接 LLM Agent 与 Windows 操作系统的 MCP 服务器：提供文件导航、应用控制、窗口/桌面 UI 交互、键鼠模拟、UI 状态捕获等工具，供接入的 MCP 客户端调用完成自动化任务。不依赖传统视觉模型或微调模型，可配合任意 LLM（视觉可选），动作间延迟约 0.2-0.5 秒。要求 Windows 10/11 与 Python 3.14+，通过 PyPI（uvx）、源码或后台任务方式安装，README 给出在多个 MCP 客户端中的配置步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MCP 服务器形式为 Agent 提供 Windows UI 自动化工具集
- 支持任意 LLM，不依赖计算机视觉技术或微调模型
- use_dom 模式支持 Chrome/Edge/Firefox 等浏览器的网页内容自动化
- 提供登录自启的后台任务（windows-mcp install/uninstall）

## 适用场景

- 让 Claude Desktop 等 MCP 客户端代为操作 Windows 应用与文件
- 用 Agent 做 Windows 桌面应用的 QA 测试与流程自动化
- 通过 DOM 模式自动化浏览器网页操作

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
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 12032 --> 13312
    line [12138, 12179, 12224, 12262, 12297, 12358, 12415, 12451, 12494, 12521, 12543, 12584, 12705, 12773, 12809, 12842, 12883, 12944, 12973, 13027, 13065, 13082, 13109, 13131, 13151, 13176, 13206]
```

2026-11-26 12,138 → 2026-12-25 13,206（+1,068）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `423d2446d150` · [字段定义](../../DATASET.md)*
