# FunplayAI/funplay-unity-mcp

⭐ 339 · C# · MIT · 推送 2026-12-03 · [GitHub](https://github.com/FunplayAI/funplay-unity-mcp) · 组织维护 · 中文 README

**让 AI 助手直接操作 Unity 编辑器的 MCP 服务器**

以 Unity Editor 包形式提供的 MCP 服务器（UPM Git URL 或 OpenUPM 安装，要求 Unity 2022.3+），内置场景创建、脚本生成、execute_code、输入模拟、截图、运行时校验、性能分析与 Play Mode 自动化等工具，供 Claude Code、Cursor、Kimi Code、LM Studio、Windsurf、Codex、VS Code Copilot 等 AI 客户端在运行中的 Unity 项目内执行操作。提供一键客户端配置写入各客户端 MCP 配置文件，默认进程内 HTTP 传输，支持按项目端口分配与实验性 Broker 模式；仅限编辑器内运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 execute_code、场景创建、脚本生成、输入模拟、截图与 Play Mode 自动化工具
- 一键 MCP 配置写入 Claude Code/Cursor/Kimi Code/Codex 等十余种客户端配置文件
- 按项目路径派生独立端口，多编辑器并行互不冲突；可选实验性 Broker 模式保持重编译期间连接
- 附带 unity-mcp-workflow 与 unity-ui-composition 两个内置项目 Skills

## 适用场景

- 一句话让 AI 助手在 Unity 里生成场景、脚本与 UI 并运行验证
- 用 AI 客户端对 Unity 项目做运行时校验与性能分析
- 在多个 Unity 项目编辑器并行时各自连接独立的 MCP 服务器

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L16: Funplay MCP for Unity is an MIT-licensed Unity Editor MCP server that lets AI assistants like Claude Code, Cursor, 
> L18: Describe your game in one sentence — your AI assistant builds it in Unity through Funplay MCP for Unity's built-in 
> L69: **Menu: Funplay → MCP Server** to start the server.

## 星数曲线

```mermaid
xychart-beta
    title "FunplayAI/funplay-unity-mcp 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 260 --> 348
    line [267, 287, 288, 290, 294, 310, 317, 324, 326, 327, 328, 329, 330, 331, 332, 334, 336, 337, 338, 339, 340, 341, 339, 339]
```

2026-11-07 267 → 2026-12-07 339（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2119c400af42` · [字段定义](../../DATASET.md)*
