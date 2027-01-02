# fabwaseem/prowess

⭐ 11 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/fabwaseem/prowess) · [官网](https://prowess.fabwaseem.com) · 个人维护

**统一管理 AI agent 技能、MCP 服务器与插件的桌面应用与 CLI**

Prowess 是一款桌面应用与命令行工具，用于在 37 个 AI coding agent（如 Claude Code、Codex、GitHub Copilot、Gemini CLI、Cursor 等）之间统一发现、安装、更新、检查和移除 skills、MCP servers 和 plugins。关键机制：安全检查在安装前读取指令/脚本/命令与 hooks 并标注可疑行、从不运行 skill 中的代码；`prowess.toml`+`prowess.lock` 支持团队可复现安装；提供版本/依赖管理、冲突检测、回滚，以及 CI 与本机策略规则。需 git，无账户无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 37 个 agent 统一管理 skills、MCP servers 与 plugins
- 安装前静态安全检查，标注可疑文件与行号，从不执行 skill 代码
- prowess.toml + prowess.lock 实现团队可复现安装
- server check 查询 npm/PyPI/GitHub 维护状态与 OSV 恶意包报告

## 适用场景

- 团队统一管理多个 AI coding agent 的技能与 MCP 服务器
- CI 中按策略限制可安装的来源与版本
- 审查待安装 skill 的内容以识别风险模式

## 场景标签

 · 领域:开发者工具/AI agent 生态管理

## 证据(README 行号)

> L7: Find, install, update, check and remove them for Claude Code, OpenAI Codex, GitHub Copilot, Gemini CLI, OpenCode, Cu
> L63: - **Reproducible projects.** `prowess.toml` lists the skills and MCP servers a project needs. `prowess.lock` record

## 星数曲线

```mermaid
xychart-beta
    title "fabwaseem/prowess 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 6 --> 12
    line [7, 8, 11, 11]
```

2026-12-27 7 → 2027-01-02 11（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c194290ef928` · [字段定义](../../DATASET.md)*
