# FunplayAI/funplay-unity-mcp

⭐ 338 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/FunplayAI/funplay-unity-mcp) · 组织维护 · 中文 README

**让 AI 编码助手直接操作 Unity 编辑器的 MCP 服务器**

以 Unity 包形式（UPM Git URL / OpenUPM）安装到 Unity 2022.3+ 编辑器内的 MCP 服务器，提供 execute_code、场景创建、脚本生成、输入模拟、截图、Play Mode 自动化等工具（Core/Full 列表 40/185 个，随 Input System 配置变化），供 Claude Code、Cursor、VS Code Copilot 等 AI 客户端在运行中的 Unity 项目内执行操作。内置一键客户端配置写入各客户端的 MCP 配置文件，按项目路径派生端口支持多编辑器并行，默认进程内 HTTP 传输，可选实验性 Broker 模式应对域重载。仅限编辑器使用，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向 AI 客户端暴露 execute_code、输入模拟、截图、Play Mode 自动化等工具（Core/Full 40/185 个）
- 内置一键客户端配置，写入选定客户端的 MCP 配置文件并可安装项目 Skills
- 按项目路径派生端口，支持多个 Unity 编辑器并行运行服务器
- Tool Exposure 支持 Core/Lite/Full 三档并估算工具定义的 token 开销

## 适用场景

- 用一句话让 AI 助手在 Unity 中搭建场景、生成脚本与 UI
- 让 AI 客户端在运行中的 Unity 项目里执行代码与编辑器自动化
- 在多个 Unity 编辑器项目上同时接入 MCP 客户端

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Funplay MCP for Unity is an MIT-licensed Unity Editor MCP server that lets AI assistants like Claude Code, Cursor, 
> L87: Tool counts depend on the project. With the Input System enabled, the standard Core/Full lists have 40/185 tools. L

## 星数曲线

```mermaid
xychart-beta
    title "FunplayAI/funplay-unity-mcp 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-19", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 337 --> 342
    line [338, 339, 340, 341, 339, 338, 339, 338, 338]
```

2026-12-02 338 → 2026-12-31 338（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d128a06c235c` · [字段定义](../../DATASET.md)*
