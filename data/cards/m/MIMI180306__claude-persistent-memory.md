# MIMI180306/claude-persistent-memory

⭐ 10 · JavaScript · MIT · 推送 2026-02-25 · [GitHub](https://github.com/MIMI180306/claude-persistent-memory) · [官网](https://mimi180306.github.io/claude-persistent-memory/index.html) · 个人维护 · 中文 README

**给 Claude Code 跨会话持久记忆的插件：混合检索注入上下文**

面向 Claude Code 的记忆插件：通过 npm 安装后自动注册 MCP 服务器与 5 个生命周期 hooks，把记忆保存为本地 SQLite（FTS5 + sqlite-vec），检索时按 0.7 向量 + 0.3 BM25 组合排序，并通过 user-prompt/pre-tool/post-tool 等 hooks 将相关记忆注入会话。记忆经 Azure OpenAI 自动结构化为 XML，支持多项目按 dataDir 隔离、聚类合并与置信度评分。要求 Node.js ≥18、macOS/Linux、约 2GB 内存运行 bge-m3 嵌入模型，LLM 结构化目前仅支持 Azure OpenAI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：BM25 全文（FTS5）+ 向量语义（sqlite-vec），0.7/0.3 组合排序
- 4 通道检索：MCP 工具按需拉取 + hooks 在提示/工具前后自动注入
- 记忆经 LLM 自动结构化为 what/when/do/warn XML，支持聚类合并与置信度评分
- 全部数据本地 SQLite 存储，多项目按 dataDir 隔离

## 适用场景

- 让 Claude Code 记住代码库事实、架构决策与 bug 修复经验
- 多项目并行开发时各自维护独立记忆库
- 会话结束后自动从转录中抽取并合并成熟记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Give Claude Code long-term memory that persists across sessions.
> L28: **4-Channel Retrieval** — Pull (MCP tools on demand) + Push (auto-inject via hooks on user prompt, pre-tool, post-t
> L55: 2. Configures `.mcp.json` (MCP server registration)

## 星数曲线

```mermaid
xychart-beta
    title "MIMI180306/claude-persistent-memory 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f0772d1654a9` · [字段定义](../../DATASET.md)*
