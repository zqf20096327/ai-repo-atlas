# Twigpine/zero

⭐ 1,797 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Twigpine/zero) · [官网](https://zero.twigpine.com) · 组织维护 · 中文 README

**本地终端 AI 编码 agent：自选模型、权限与沙箱可控**

用 Go 编写的终端编码 agent，可检查仓库、编辑文件、运行命令、使用浏览器/终端辅助工具，并在本地磁盘保留可搜索、可恢复的会话。支持 25+ 模型提供方及任意 OpenAI/Anthropic 兼容端点，含 Ollama、LM Studio 等本地运行时。通过权限门控与沙箱策略限制文件写入、shell、网络访问；提供 TUI（模型/提供方选择器、图像输入、slash 命令）与可脚本化的 headless exec（stream-JSON I/O、退出码供 CI 使用），并支持 MCP、skills、plugins 与 subagents 扩展。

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

- 支持 OpenAI/Anthropic/Gemini/Ollama 等 25+ 提供方及兼容端点
- 权限门控与沙箱策略：文件写入、shell、网络均受控
- 本地会话存储于磁盘，可搜索、可恢复、可 fork
- TUI 与 headless exec 双模式，stream-JSON 供 CI 集成

## 适用场景

- 在终端里让 AI 检查仓库、修测试、重构代码
- 本地模型（Ollama/LM Studio）驱动离线编码助手
- 在 CI 中以 stream-JSON 方式脚本化运行编码任务
- 按权限/沙箱策略约束 agent 的文件与网络操作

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1781 --> 1798
    line [1782, 1783, 1782, 1783, 1782, 1783, 1785, 1787, 1790, 1791, 1792, 1793, 1794, 1793, 1792, 1793, 1794, 1795, 1796, 1797, 1797]
```

2026-11-25 1,782 → 2026-12-24 1,797（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f5c96e2eb96c` · [字段定义](../../DATASET.md)*
