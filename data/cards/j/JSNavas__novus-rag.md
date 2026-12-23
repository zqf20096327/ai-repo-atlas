# JSNavas/novus-rag

⭐ 4 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/JSNavas/novus-rag) · [官网](https://pypi.org/project/novus-rag/) · 个人维护

**给 AI 编码代理提供跨仓库结构地图的 MCP 服务器**

以 MCP 服务器和 CLI 形式运行，用 tree-sitter AST 与图索引为仓库构建本地结构地图，覆盖路由链、调用方、数据库表、业务规则与项目约定，并以 path:line 引用作为证据，供 OpenCode、Claude Code、Cursor 等 MCP 客户端在编辑代码前查询。索引分结构层（无需 LLM）与 LLM 摘要层，可选 Engram 记忆跨会话恢复任务与决策。仅支持 macOS 与 Linux、Python 3.13–3.15，静态索引不追踪未提交修改。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨仓库影响追踪：前端调用→网关路由→后端处理→数据表，附 path:line 证据
- 结构索引不依赖 LLM，LLM 推断内容明确标记，可全本地运行（Ollama + nomic-embed-text）
- review_change 运行编译器/linter 检查，verify_task 强制探针先行验证
- 内置 demo 命令可在隔离目录中生成合成项目并索引演示

## 适用场景

- 让编码代理在多仓库微服务项目中编辑前了解路由与调用链
- 约束代理遵守团队命名、分层、校验等既有代码约定
- 在小模型执行任务前预置架构地图以减少探索性调用
- 跨会话恢复被推迟的任务与架构决策

## 场景标签

`编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L11: Novus Rag is an MCP server and CLI that builds a local structural map of your repositories for **OpenCode, Codex, C
> L39: **Requirements:** `uv`, `git`, Python **3.13–3.15**, and an MCP client (macOS & Linux). **OpenCode is the recommend
> L129: |Structural index (AST + graph)|dependencies, routes, tables, callers, literal bodies, naming patterns|No|

## 星数曲线

```mermaid
xychart-beta
    title "JSNavas/novus-rag 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-15", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0eaacc5a3a2c` · [字段定义](../../DATASET.md)*
