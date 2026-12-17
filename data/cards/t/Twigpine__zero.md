# Twigpine/zero

⭐ 1,794 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Twigpine/zero) · [官网](https://zero.twigpine.com) · 组织维护

**本地终端里的可自托管 AI 编码代理 CLI**

Zero 是运行在本地终端的 AI 编码代理，提供交互式 TUI 与可脚本化的 `zero exec` 两种形态，可检查仓库、编辑文件、执行命令、调用浏览器/终端辅助工具。用户自选模型供应商并按权限级别控制代理行为：文件写入、shell 命令、网络访问均经过权限门控与沙箱策略，会话保存在本地磁盘可搜索、可恢复。通过 npm 包装包、安装脚本或 Go 源码构建分发，支持 MCP、技能、插件、钩子与子代理扩展，Linux 原生沙箱依赖 Bubblewrap。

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

- 支持 OpenAI/Anthropic/OpenAI-兼容端点等 25+ 供应商接入，含 Ollama、LM Studio 本地模型检测
- 权限与沙箱策略：写入限工作区、命令与网络访问需授权、密钥脱敏
- headless `zero exec` 支持 text/JSON/stream-JSON I/O、隔离 worktree 与退出码，可用于 CI
- 本地持久会话：可搜索、可恢复、可 fork，不作为遥测上传

## 适用场景

- 在终端中让 AI 代理修复失败的测试或重构代码
- 在 CI 中以 stream-JSON 协议脚本化调用编码代理
- 用本地 Ollama/LM Studio 模型运行编码代理
- 对代理的文件写入与命令执行做细粒度权限管控

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Zero is an AI coding agent for your local terminal. It can inspect a repository,
> L80: - **Use the model you want.** Bring OpenAI, Anthropic, Gemini, Groq, OpenRouter,
> L83: - **Stay in control.** File writes, shell commands, network access, and

## 星数曲线

```mermaid
xychart-beta
    title "Twigpine/zero 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1781 --> 1795
    line [1782, 1784, 1786, 1783, 1782, 1783, 1782, 1783, 1782, 1783, 1785, 1787, 1790, 1791, 1792, 1793, 1794, 1793, 1792, 1793, 1793]
```

2026-11-18 1,782 → 2026-12-17 1,793（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9a74972786da` · [字段定义](../../DATASET.md)*
