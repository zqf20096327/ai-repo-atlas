# Twigpine/zero

⭐ 1,801 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Twigpine/zero) · [官网](https://zero.twigpine.com) · 组织维护

**终端里的本地 AI 编码代理：自选模型与权限运行**

运行于本地终端的 Go 编写编码代理，可检查仓库、编辑文件、执行命令、调用浏览器/终端辅助工具，并提供磁盘上的持久会话。用户可自选模型与权限级别，文件写入、shell 命令、网络访问等副作用经权限与沙箱策略管控。支持 TUI 交互与可脚本化的 zero exec（text/JSON/stream-JSON I/O、worktree 隔离、CI 退出码），并可经 MCP、skills、plugins、hooks、subagents 扩展。通过 npm、安装脚本或 Go 源码构建分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 25+ 模型提供方，含 OpenAI/Anthropic 兼容端点与本地模型检测（Ollama、LM Studio）
- 权限与沙箱策略：写入范围限定、命令/网络 permission-gated、--add-dir 授予额外写根
- zero exec 无头模式支持 stream-JSON 协议、隔离 worktree 与 CI 退出码
- 会话存储于本地磁盘，可搜索、可 resume/fork

## 适用场景

- 在终端用自选模型让代理修复失败的测试或重构代码
- 在 CI 中以脚本方式运行编码任务并按退出码判断结果
- 在受限权限/沙箱下让代理执行文件编辑与 shell 命令
- 通过 MCP、skills 与 subagents 扩展代理工具集

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Zero is an AI coding agent for your local terminal. It can inspect a repository,
> L84: - **Use the model you want.** Bring OpenAI, Anthropic, Gemini, Groq, OpenRouter,
> L100: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "Twigpine/zero 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1784 --> 1802
    line [1785, 1787, 1790, 1791, 1792, 1793, 1794, 1793, 1792, 1793, 1794, 1795, 1796, 1797, 1796, 1797, 1799, 1801]
```

2026-12-02 1,785 → 2026-12-31 1,801（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `655613b0fad0` · [字段定义](../../DATASET.md)*
