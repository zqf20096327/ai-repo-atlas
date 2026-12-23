# CursorTouch/Windows-MCP

⭐ 13,151 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/CursorTouch/Windows-MCP) · 组织维护 · 中文 README

**让 AI agent 通过 MCP 操控 Windows 系统的服务器**

Windows-MCP 是一个开源 MCP 服务器，在 LLM 与 Windows 操作系统之间提供桥梁，暴露文件导航、应用控制、UI 交互、窗口捕获、键盘鼠标模拟等工具，供 Claude Desktop、Gemini CLI、Codex 等客户端调用。不依赖计算机视觉或特定微调模型，可与任意 LLM 配合（视觉可选）；提供 DOM 模式过滤浏览器 UI 元素以专注网页内容自动化。支持 stdio/SSE/streamable-http 传输，可注册为登录时自启动的定时任务。仅支持 Windows 10/11，需要 Python 3.14+。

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

- 与 Windows UI 元素原生交互：打开应用、控制窗口、模拟输入
- 兼容任意 LLM，无需传统计算机视觉或微调模型
- DOM 模式支持 Chrome/Edge/Firefox 网页自动化
- 支持注册为登录自启动后台任务并输出日志

## 适用场景

- 用自然语言让 agent 操控 Windows 完成文件与应用操作
- 对 Windows 应用做 QA 测试自动化
- 通过 LLM 客户端自动化浏览器网页操作

## 场景标签

`GUI 自动化` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: **Windows-MCP** is a lightweight, open-source project that enables seamless integration between AI agents and the W
> L31: - Windows-MCP is now available on PyPI (thus supports `uvx windows-mcp`)
> L359: Windows-MCP runs directly on your Windows machine and exposes its tools to the connected MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "CursorTouch/Windows-MCP 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 11901 --> 13264
    line [12014, 12061, 12138, 12179, 12224, 12262, 12297, 12358, 12415, 12451, 12494, 12521, 12543, 12584, 12705, 12773, 12809, 12842, 12883, 12944, 12973, 13027, 13065, 13082, 13109, 13131, 13151]
```

2026-11-24 12,014 → 2026-12-23 13,151（+1,137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `c585bcd4762c` · [字段定义](../../DATASET.md)*
