# CursorTouch/Windows-MCP

⭐ 13,270 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/CursorTouch/Windows-MCP) · 组织维护

**让 AI agent 操控 Windows 的 MCP 服务器**

Windows-MCP 是一个开源 MCP 服务器，桥接 LLM 与 Windows 操作系统，向 AI agent 提供文件导航、应用控制、UI 交互、QA 测试等工具。基于 Windows UIA 与键鼠模拟实现，不依赖传统计算机视觉或微调模型，可配合任意 LLM 使用。通过 uvx 从 PyPI 运行，支持 stdio/SSE/streamable-http 传输，可注册为登录后台任务；README 给出在 Claude Desktop、Perplexity Desktop、Gemini CLI、Qwen Code、Codex、Claude Code 等客户端的配置方法。要求 Windows 10/11 与 Python 3.14+。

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

- MCP 服务器形式，提供文件导航、应用控制、UI 交互、QA 测试等工具
- 支持任意 LLM，可选视觉，动作延迟 0.2–0.5 秒
- DOM 模式浏览器自动化，支持 Chrome/Edge/Firefox 等多种浏览器
- 可通过 uvx 从 PyPI 运行，支持登录时后台启动

## 适用场景

- 让 AI agent 自动化操作 Windows 应用与界面
- 用 LLM agent 执行 Windows 上的 QA 测试
- 通过对话控制浏览器完成网页自动化任务

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: **Windows-MCP** is a lightweight, open-source project that enables seamless integration between AI agents and the W
> L31: - Windows-MCP is now available on PyPI (thus supports `uvx windows-mcp`)
> L52: - **Use Any LLM (Vision Optional)**

## 星数曲线

```mermaid
xychart-beta
    title "CursorTouch/Windows-MCP 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 12162 --> 13370
    line [12262, 12297, 12358, 12415, 12451, 12494, 12521, 12543, 12584, 12705, 12773, 12809, 12842, 12883, 12944, 12973, 13027, 13065, 13082, 13109, 13131, 13151, 13176, 13206, 13224, 13250, 13270]
```

2026-11-29 12,262 → 2026-12-28 13,270（+1,008）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `4a1cae9593ad` · [字段定义](../../DATASET.md)*
