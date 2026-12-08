# CursorTouch/Windows-MCP

⭐ 12,584 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/CursorTouch/Windows-MCP) · 组织维护

**让 AI agent 通过 MCP 操控 Windows 的服务器**

Windows-MCP 是连接 AI agent 与 Windows 操作系统的 MCP 服务器，提供文件导航、应用启动、窗口控制、键盘鼠标模拟、UI 状态捕获等工具，支持浏览器 DOM 模式网页自动化。动作延迟 0.2–0.5 秒。可配置到 Claude Desktop、Claude Code、Gemini CLI、Qwen Code、Codex、Perplexity Desktop、Autohand Code 等客户端，支持 stdio/SSE/streamable-http 传输，并可注册为登录时启动的后台任务。要求 Windows 10/11、Python 3.14+ 与 uv 包管理器。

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

- 提供键盘鼠标模拟、应用控制、窗口/UI 状态捕获的自动化工具集
- 兼容任意 LLM，不依赖计算机视觉或特定微调模型
- 支持 Chrome/Edge/Firefox 的 DOM 模式网页自动化
- 可注册为 Windows 计划任务，在每次登录时后台运行

## 适用场景

- 让 Claude Desktop 等客户端用自然语言操作 Windows 应用与文件
- 对 Windows 桌面应用做 UI 自动化与 QA 测试
- 在 WSL 中通过 powershell.exe 桥接运行 Windows 侧自动化

## 场景标签

`GUI 自动化` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: **Windows-MCP** is a lightweight, open-source project that enables seamless integration between AI agents and the W
> L52: - **Use Any LLM (Vision Optional)**
> L85: uvx windows-mcp serve

## 星数曲线

```mermaid
xychart-beta
    title "CursorTouch/Windows-MCP 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 11220 --> 12663
    line [11340, 11480, 11520, 11575, 11625, 11670, 11717, 11763, 11834, 11871, 11904, 11949, 11986, 12014, 12061, 12138, 12179, 12224, 12262, 12297, 12358, 12415, 12451, 12494, 12521, 12543, 12543]
```

2026-11-08 11,340 → 2026-12-08 12,543（+1,203）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `74f7aa08c956` · [字段定义](../../DATASET.md)*
