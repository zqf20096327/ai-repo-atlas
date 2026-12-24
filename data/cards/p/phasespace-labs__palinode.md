# phasespace-labs/palinode

⭐ 46 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/phasespace-labs/palinode) · [官网](https://phasespace.co) · 个人维护

**给编码代理提供可审计、可纠正的项目记忆服务**

以 Markdown 文件与 Git 仓库为存储的项目记忆服务：保存决策及其原因，供同一或不同编码代理在后续会话中检索；通过文件监视器建立 SQLite-vec 向量与 FTS5 关键词混合索引（RRF 融合），提供本地 Web 检查器、REST API、CLI 与 MCP 服务器四种接口。归档保留 Git 历史可恢复；每周由 LLM 生成结构化合并操作并作为可回滚的 Git 提交落地。运行需 Python 3.11+ 与 Git，嵌入可用本地 BGE-M3（Ollama）或远程端点，也可选纯词法模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：BM25 + 向量搜索经 RRF 融合，索引为单文件 SQLite
- 记忆以 Git 管理的 Markdown 存储，提供 blame/diff/rollback 工具
- MCP 服务器一次部署，支持 Claude Code、Cursor、Windsurf、Zed 等多客户端
- 自动捕获与会话摘要通过 per-client hook（Claude Code / Codex）选择启用

## 适用场景

- 跨会话让编码代理检索项目历史决策及其理由
- 纠正或替换过时决策且保留完整审计历史
- 团队/个人在同一记忆服务上接入多个 IDE 与代理框架

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: Palinode runs as a local service on your machine, and your coding agent connects
> L92: All platforms share the same MCP server — install once on your server, connect from any IDE. **docs/HARNESSES.md is
> L119: Set up once on a server. Connect from any machine, any IDE, any agent framework. The MCP server is a pure HTTP cli

## 星数曲线

```mermaid
xychart-beta
    title "phasespace-labs/palinode 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-25 46 → 2026-12-24 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4f6dc5d30142` · [字段定义](../../DATASET.md)*
