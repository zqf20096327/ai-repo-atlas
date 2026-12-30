# IEZhu/Agents

⭐ 17 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/IEZhu/Agents) · [官网](https://agents-core.ai) · 个人维护

**为 AI 编码客户端提供专家角色、工作流与项目记忆的本地 MCP 服务器**

一个本地 MCP 服务器，面向 Claude Code、Codex、Cursor 等 MCP 客户端：按任务路由到专家角色（reviewer、architect 等）并加载对应技能与规则，提供 Markdown 工作流由宿主模型以自身工具执行、有界的委派 worker（含结果验证与 workmap 分阶段编排）、每仓库的记忆与可搜索历史。核心服务器无需外部 API key，需 Python 3.11+ 并下载约 1.1 GB 本地嵌入模型；文件编辑与 shell 命令仍由宿主客户端执行。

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

- 按任务路由专家角色，跨轮次保持角色连续性
- Markdown 工作流（PR review、文档刷新）由宿主模型执行
- 有界委派 worker：结构化结果契约与验证，支持 workmap 分阶段编排
- 每仓库项目记忆与已验证事实（validated claims）

## 适用场景

- 在 Claude Code/Codex/Cursor 中按任务激活专家角色做代码评审或架构设计
- 为 PR 评审、文档刷新等仓库流程定义可重复执行的工作流
- 让多个 worker 分阶段处理任务而不把全部结果塞进上下文
- 跨多个 MCP 客户端共享项目记忆与个人流程配置

## 场景标签

`提示工程` `工作流自动化` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: Agents-Core is one local MCP server for Claude Code, Codex, Cursor, Claude Desktop, Antigravity and other MCP client
> L59: The core server needs no external API key. Setup requires Python 3.11+ and downloads a local embedding model (about
> L94: The server exposes MCP tools that any compatible client can call. The

## 星数曲线

```mermaid
xychart-beta
    title "IEZhu/Agents 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-30"]
    y-axis "stars" 13 --> 18
    line [14, 15, 17, 17]
```

2026-12-01 14 → 2026-12-30 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `41c720466cf4` · [字段定义](../../DATASET.md)*
