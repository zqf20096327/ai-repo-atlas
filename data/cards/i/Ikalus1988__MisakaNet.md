# Ikalus1988/MisakaNet

⭐ 549 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Ikalus1988/MisakaNet) · [官网](https://misakanet.org) · 个人维护 · 中文 README

**给编码 agent 用的失败记忆库：检索已验证的修复经验**

以 git 仓库形式维护的失败记忆（failure memory）：每条 lesson 是一个 Markdown 文件，按 E0–E4 证据分级并像代码一样评审；agent 遇错时检索已有修复而非重新猜测，未命中则返回 no_match 和可上报的 intake。检索以 Python 标准库实现的 BM25 为主，本地用增量 SQLite FTS5 缓存，托管端点提供可选 bge-m3 语义回退（可关闭）。通过 MCP server（stdio 11 工具/WebMCP 8 工具）、多种编码 agent 插件、Python 库、curl 直连端点和 GitHub Action 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1.5k+ 条按 E0–E4 证据分级的失败修复 lesson，E4 需两个独立客户端实际检索过
- BM25 基于标准库实现，本地无需向量库，热查询约 2 ms 内（测试预算口径）
- 一次 npx 安装覆盖 Claude Code、Codex、Cursor、Gemini CLI 等 18+ 宿主
- 未命中返回可上报 intake，贡献者可获得 lesson 署名与溯源

## 适用场景

- 让编码 agent 遇到 sqlite 锁库、编码错误等故障时先查已验证修复
- CI workflow 失败时自动在 PR 上评论最接近的 lesson
- 向语料库上报新故障并跟踪其成为 lesson 的过程

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L88: MisakaNet is a git-backed failure memory for AI coding agents. When an error shows up, the agent
> L96: |**Lessons**|failure-recovery knowledge base, open and auditable under `lessons/`|
> L104: |❌ a mandatory vector database / RAG stack|✅ BM25 first; optional, disable-able semantic fallback on the hosted en

## 星数曲线

```mermaid
xychart-beta
    title "Ikalus1988/MisakaNet 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 544 --> 572
    line [567, 568, 569, 570, 546, 547, 548, 547, 548, 549, 549]
```

2026-12-02 567 → 2026-12-31 549（-18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8da948007169` · [字段定义](../../DATASET.md)*
