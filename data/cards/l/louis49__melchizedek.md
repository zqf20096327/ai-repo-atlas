# louis49/melchizedek

⭐ 10 · TypeScript · MIT · 推送 2026-06-21 · [GitHub](https://github.com/louis49/melchizedek) · 个人维护

**为 Claude Code 提供本地持久记忆与混合搜索的 MCP 服务器**

读取 Claude Code 的会话 JSONL 记录并自动建立索引，通过 MCP 工具提供跨项目历史检索：BM25（FTS5）+ 文本/代码双向量（MiniLM/Jina）+ RRF 融合 + 可选重排序，四级管线逐级降级，缺任一组件仍可运行。单文件 SQLite 存储，完全本地运行、零配置、无需 API key。提供渐进式检索模式（搜索/上下文/全文三层）以减少 token 消耗。需 Node.js ≥ 20 与 Claude Code ≥ 2.0；面向 Claude Code 用户。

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

- BM25 + 双向量 + RRF + 重排序的混合搜索管线，四级降级
- 自动回填索引全部历史会话，跨项目检索
- 渐进式检索（search/context/full 三层）降低 token 消耗
- <private> 标签内容索引前脱敏，零遥测

## 适用场景

- 让 Claude Code 记住并检索以往会话中的调试与架构决策
- 在新项目中查找其他项目里解决过的同类错误
- 本地离线环境下持久化开发对话历史

## 场景标签

`语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Persistent memory for Claude Code.** Automatically indexes every conversation and provides production-grade hybri
> L62: claude mcp add --scope user melchizedek -- melchizedek-server
> L161: ||Melchizedek|claude-historian-mcp|claude-mem|episodic-memory|mcp-memory-service|

## 星数曲线

```mermaid
xychart-beta
    title "louis49/melchizedek 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `a67206fd8544` · [字段定义](../../DATASET.md)*
