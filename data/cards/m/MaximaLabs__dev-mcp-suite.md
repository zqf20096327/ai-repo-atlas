# MaximaLabs/dev-mcp-suite

⭐ 97 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/MaximaLabs/dev-mcp-suite) · [官网](https://maximalabs.tech) · 个人维护

**给 AI 编码代理提供持久记忆、会话交接与检查点的本地 MCP 服务器套件**

四个本地运行的零遥测 MCP 服务器，面向个人开发者与 vibe coder：project-memory 提供 Markdown 知识库与 384 维本地向量检索，devjournal 记录进度、保存/恢复会话上下文并压缩日志，checkpoint 提供独立于 git 的文件快照与回滚，context-pack 提供增量索引、任务简报、依赖影响分析与提交前安全审计。通过 npx init 一条命令写入 Codex CLI、Claude Code、Cursor 等客户端配置，数据全部存本地，支持离线隔离运行。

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

- 四服务器：project-memory / devjournal / checkpoint / context-pack
- 本地零依赖 384 维词频哈希向量检索，可选远程 embeddings 端点
- 一条 npx init 命令自动配置多个已安装 AI 工具的 MCP 配置
- git-independent 检查点与 pack_audit 密钥泄露检查

## 适用场景

- AI 代理会话重置后一键恢复项目上下文
- 重构前创建不污染 git 历史的恢复点
- 提交前检查 .gitignore 缺失与 API key 泄露
- 离线/无网络环境下为编码代理提供本地语义检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Dev MCP Suite** is four local, zero-telemetry MCP (Model Context Protocol) servers built for solo developers and 
> L3: > Local-first MCP servers that give coding agents persistent project memory, session handoff/resume, and git-indepen

## 星数曲线

```mermaid
xychart-beta
    title "MaximaLabs/dev-mcp-suite 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-25", "2027-01-01"]
    y-axis "stars" 95 --> 98
    line [96, 97, 97]
```

2026-12-01 96 → 2027-01-01 97（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7aa401374c41` · [字段定义](../../DATASET.md)*
