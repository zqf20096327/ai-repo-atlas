# 0xTaoZ/brain-recall

⭐ 39 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/0xTaoZ/brain-recall) · 个人维护

**给编码 agent 提供跨工具共享本地记忆的 CLI+MCP 检索框架**

将 Claude Code、Codex、Gemini CLI、OpenCode、Cursor 等编码 agent 已写入磁盘的会话日志与记忆文件原样索引进本地 SQLite 全文检索库，配合 git 版本化的规则层（CLAUDE.md/AGENTS.md 约定）组成两层记忆。检索走词法三元组索引，无 LLM 调用、无网络请求，命中带 file:line 出处；ingest 前做密钥脱敏与无关内容过滤。通过 pip 安装，提供 CLI 与 MCP server 两种接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Raw-RAG 路线：原样索引会话日志，写入时不做 LLM 抽取改写
- 本地 SQLite 全文索引，无 LLM 调用、无服务器、无数据外发
- ingest 前脱敏密钥，命中带 file:line 可审计出处
- MCP server 接入（uvx brain-recall mcp）供 Cursor、Claude Desktop 等客户端使用

## 适用场景

- 让 Claude Code 直接回答'上次怎么修的这个问题'而不重做调查
- 团队多个 agent（Codex 周一修的 bug，Claude Code 周五也能查到）
- 在办公笔记本上本地索引历史会话，密钥不进索引
- 缩短长会话：用 2k token 检索代替重读 56k token 会话

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: **One memory framework for every coding agent, every model and every teammate.**
> L9: Claude Code, Codex, Gemini CLI, OpenCode: each agent keeps its own notes, and
> L41: In Cursor, Claude Desktop or any MCP client: `uvx brain-recall mcp` (details).

## 星数曲线

```mermaid
xychart-beta
    title "0xTaoZ/brain-recall 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 10 --> 41
    line [12, 37, 39, 39]
```

2026-12-06 12 → 2026-12-12 39（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `eb19d0bf1ecd` · [字段定义](../../DATASET.md)*
