# yusong652/itasca-mcp

⭐ 244 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/yusong652/itasca-mcp) · [官网](https://pypi.org/project/itasca-mcp/) · 组织维护 · 中文 README

**通过 MCP 让 AI 代理对话式操作 ITASCA 岩土仿真软件**

一个 MCP server，将 AI 代理连接到 ITASCA 的岩土力学仿真软件（PFC、FLAC、3DEC、MPoint、MassFlow），提供 7 个工具：2 个文档浏览/检索工具（无需引擎运行）与 5 个执行工具（交互 REPL、任务提交、进度监控、中断、历史）。引擎与代理以独立进程运行，保留引擎 GUI，代理可读取运行中任务的中间状态并调整继续。执行工具需在引擎内置 Python 中安装 bridge 包。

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

- 代理与引擎分离进程，仿真跨会话/跨代理可达且保留 GUI
- 7 个 MCP 工具：文档检索 + REPL/任务提交/监控/中断
- 提供各引擎各版本的可检索文档（命令、Python API、FISH）
- 兼容 Claude Code、Codex CLI、GitHub Copilot CLI 等多种 MCP 客户端

## 适用场景

- 用自然语言对话驱动 PFC/FLAC/3DEC 岩土仿真
- 让 AI 代理提交长时仿真为后台任务并跟踪进度
- 代理在写代码前检索引擎文档以确认可用命令
- 研究者按论文引用此 MCP 方案

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **itasca-mcp** connects AI agents to ITASCA's geomechanics simulation software — PFC, FLAC, 3DEC, MPoint, and MassF
> L29: - **Multi-client compatible** — works with Claude Code, Codex CLI, Antigravity CLI, GitHub Copilot CLI, OpenCode, t
> L31: ## Tools (7)

## 星数曲线

```mermaid
xychart-beta
    title "yusong652/itasca-mcp 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 218 --> 246
    line [220, 227, 228, 229, 230, 231, 232, 233, 234, 235, 238, 239, 240, 242, 243, 244]
```

2026-11-07 220 → 2026-12-07 244（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `037a7b419577` · [字段定义](../../DATASET.md)*
