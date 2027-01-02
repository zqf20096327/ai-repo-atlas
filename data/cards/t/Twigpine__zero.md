# Twigpine/zero

⭐ 1,801 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Twigpine/zero) · [官网](https://zero.twigpine.com) · 组织维护

**本地终端中的 AI 编码代理，用户自选模型与权限**

Zero 是运行于本地终端的 AI 编码代理，用 Go 编写。它可检查仓库、编辑文件、运行命令，并支持浏览器/终端控制助手与可持久化的本地会话。关键机制包括：权限与沙箱策略（文件写入限于工作区、shell 与网络访问需授权）、支持 25+ 模型提供方及任意 OpenAI/Anthropic 兼容端点、TUI 与可脚本化的 headless exec 两种运行方式、会话存储在本地磁盘不上传遥测、通过 MCP 服务器/技能/插件/钩子/子代理扩展。安装途径为 npm 包、安装脚本或 Go 源码构建（需 Go 1.26.12+）；Linux 原生沙箱需 Bubblewrap。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 25+ 模型提供方与任意 OpenAI/Anthropic 兼容端点
- 权限与沙箱策略：写入范围、shell、网络均门控
- TUI 与可脚本化的 zero exec（text/JSON/stream-JSON，适配 CI）
- 通过 MCP、技能、插件、钩子与子代理扩展

## 适用场景

- 在终端中让代理修改代码、修复失败的测试
- 在 CI 中以 headless exec 与退出码自动化代码任务
- 用本地模型（Ollama/LM Studio）在本地运行编码代理
- 按会话管理上下文、恢复或回滚编辑过程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Zero is an AI coding agent for your local terminal. It can inspect a repository,
> L84: - **Use the model you want.** Bring OpenAI, Anthropic, Gemini, Groq, OpenRouter,
> L154: On Linux, native sandboxing needs Bubblewrap. The main `zero` binary re-executes

## 星数曲线

```mermaid
xychart-beta
    title "Twigpine/zero 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1786 --> 1802
    line [1787, 1790, 1791, 1792, 1793, 1794, 1793, 1792, 1793, 1794, 1795, 1796, 1797, 1796, 1797, 1799, 1801, 1800, 1800]
```

2026-12-04 1,787 → 2027-01-02 1,800（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1959bc6fafa9` · [字段定义](../../DATASET.md)*
