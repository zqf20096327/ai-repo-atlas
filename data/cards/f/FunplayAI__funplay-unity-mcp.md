# FunplayAI/funplay-unity-mcp

⭐ 339 · C# · MIT · 推送 2026-12-10 · [GitHub](https://github.com/FunplayAI/funplay-unity-mcp) · 组织维护 · 中文 README

**让 AI 编码助手直接操作 Unity 编辑器的 MCP 服务器**

MIT 许可的 Unity Editor MCP 服务器，提供场景创建、脚本生成、运行时校验、输入模拟、截图与 Play Mode 自动化等工具，供 Claude Code、Cursor、Kimi Code、LM Studio、Windsurf、Codex、VS Code Copilot 等客户端在运行中的 Unity 项目内执行操作。支持 UPM Git URL 与 OpenUPM 安装，内置一键客户端配置、按项目派生端口、进程内 HTTP 传输与实验性 Broker 模式，附带 workflow 与 UI 两类内置项目 Skills。仅限编辑器环境运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 execute_code、输入模拟、截图与 Play Mode 自动化等 MCP 工具
- 内置一键 MCP 配置，支持多客户端及 Configure + Skills 安装
- 按项目路径派生端口，支持多 Unity 工程并行连接
- 实验性 Broker 模式在脚本重编译/域重载期间保持连接

## 适用场景

- 用一句描述让 AI 助手在 Unity 中生成场景、脚本与 UI
- 让 AI 客户端读取编辑器截图并验证运行结果
- 在多个 Unity 工程间并行连接各自的 MCP 服务器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  The Most Advanced MCP Server for Unity Editor
> L16: Funplay MCP for Unity is an MIT-licensed Unity Editor MCP server that lets AI assistants like Claude Code, Cursor, 
> L79: Open **Funplay → Tool Exposure** if you want to edit the exact tools exposed by `core` or `full`.

## 星数曲线

```mermaid
xychart-beta
    title "FunplayAI/funplay-unity-mcp 星数(近 18 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13"]
    y-axis "stars" 315 --> 343
    line [317, 324, 326, 327, 328, 329, 330, 331, 332, 334, 336, 337, 338, 339, 340, 341, 339, 339]
```

2026-11-14 317 → 2026-12-13 339（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `47e3d9a37968` · [字段定义](../../DATASET.md)*
