# DevMando/MandoCode

⭐ 19 · C# · MIT · 推送 2026-12-18 · [GitHub](https://github.com/DevMando/MandoCode) · 个人维护

**.NET 终端工作台：并行运行本地 Ollama 与外部编程 Agent**

基于 .NET 10 与 RazorConsole 的开源终端工作区，用于 AI 辅助开发。内置两条路径：经 Microsoft Agent Framework 驱动的本地 Ollama Agent（本地模型无需 API key），以及通过 Agent Client Protocol 接入 Claude Code、Codex 等外部 Agent。每个工作区最多四个并行 Agent，提供上下文快照导入、Agent 历史恢复、@提及协作、文件浏览器与 Git 审查、MCP 服务器管理与技能安装。经 NuGet 以 dotnet 全局工具安装，另有 WinUI 3 桌面版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每工作区最多四个独立 Agent，本地与 ACP 外部 Agent 可互相协作
- 上下文快照保存与跨 Agent 导入，历史会话可按名称/项目搜索恢复
- 内置 MCP 桥接与 MCP 服务器管理（stdio/HTTP，兼容 Claude Desktop 配置）
- 技能可从 Git/ZIP/本地文件夹安装或自行编写

## 适用场景

- 在终端里用本地模型并行处理多个编程任务
- 同时运行 Claude Code/Codex 与本地 Agent 并互相委托任务
- 在切换 Agent 时携带会话摘要与上下文
- 统一管理 MCP 服务器与可复用技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: **MandoCode is an open-source terminal workspace for AI-assisted development.** Run native Ollama agents and extern
> L24: Native agents use Microsoft Agent Framework and Ollama. External agents keep their own runtime, authentication, and

## 星数曲线

```mermaid
xychart-beta
    title "DevMando/MandoCode 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-07", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 19, 19]
```

2026-11-25 18 → 2026-12-24 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9794a0c9fd89` · [字段定义](../../DATASET.md)*
