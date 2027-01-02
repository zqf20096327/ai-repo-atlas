# aunysillyme-dev/shared-agent-memory

⭐ 8 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/aunysillyme-dev/shared-agent-memory) · [官网](https://aunysillyme.dev/projects/shared-agent-memory/) · 个人维护

**为 AI 编码代理提供跨工具共享本地记忆的收集与检索工具**

面向使用 Claude Code、Codex CLI、Gemini CLI 等编码代理的开发者：安装一个收集器、本地 SQLite 向量库和一个 MCP 检索工具，把各代理的记忆文件收集到同一存储，存储前经 gitleaks 扫描，任何支持 MCP stdio 的宿主可通过 memory_search 检索。嵌入由本地 Ollama 提供，隐私规则可按标签限制查询代理的访问范围，支持定时收集、TLS 私网部署与卸载备份恢复。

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

- SQLite+sqlite-vec 本地存储，嵌入由本地 Ollama 的 nomic-embed-text 提供
- 存储前强制 gitleaks 秘密扫描，扫描缺失即拒收整批
- privacy-tags 规则按标签限制各代理的检索权限
- 搜索带时间衰减排序与跨代理笔记取代机制

## 适用场景

- 让多个编码代理共享项目约定等上下文记忆
- 本地集中管理代理记忆文件并防止秘密泄露
- 按代理身份控制哪些记忆可被读取

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Shared memory for AI coding agents: installs a collector, a local SQLite vector store and one MCP search tool so 
> L16: **With:** the memory files you choose are collected into one SQLite store, scanned before storing, and searchable t
> L120: - SQLite with sqlite-vec holds text, vectors, provenance and tags.

## 星数曲线

```mermaid
xychart-beta
    title "aunysillyme-dev/shared-agent-memory 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 9
    line [5, 7, 8, 8]
```

2026-12-28 5 → 2027-01-02 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `887ff8026ba5` · [字段定义](../../DATASET.md)*
