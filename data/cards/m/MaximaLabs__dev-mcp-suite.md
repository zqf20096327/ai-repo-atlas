# MaximaLabs/dev-mcp-suite

⭐ 96 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/MaximaLabs/dev-mcp-suite) · [官网](https://maximalabs.tech) · 个人维护

**给 AI 编程代理提供持久记忆、会话交接与检查点的本地 MCP 服务器套件**

五个本地运行、零遥测的 MCP 服务器（四个核心 + 可选 armada），面向独立开发者与 vibe coder。功能包括：Markdown 形式的持久项目记忆库（含 384 维本地向量检索）、防上下文压缩的会话日志与交接恢复、独立于 git 的文件快照与回滚、仓库索引与任务简报生成。一条 init 命令自动写入 Codex CLI、Claude Code、Cursor 等客户端配置；支持离线/气隙模式运行。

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

- project-memory：Markdown 知识库 + 零依赖本地 384 维向量检索（MCP_LOCAL_EMBED=true）
- devjournal：会话交接/恢复与日志压缩（宣称降低 token 开销）
- checkpoint：独立于 git 的 1 秒文件快照与即时回滚
- 一条 npx init 命令自动配置多种 MCP 客户端

## 适用场景

- 会话重置后让 AI 代理一键恢复项目上下文
- AI 大规模重构前创建文件快照以便回滚
- 离线环境下保存与检索项目架构决策记录
- 提交前用 pack_audit 检查 .gitignore 缺失与密钥泄漏

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Local-first MCP servers that give coding agents persistent project memory, session handoff/resume, and git-indepen
> L21: **Dev MCP Suite** is five local, zero-telemetry MCP (Model Context Protocol) servers (four core + optional armada) 

## 星数曲线

```mermaid
xychart-beta
    title "MaximaLabs/dev-mcp-suite 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-19"]
    y-axis "stars" 95 --> 97
    line [96, 96]
```

2026-11-23 96 → 2026-12-19 96（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `279219490f56` · [字段定义](../../DATASET.md)*
