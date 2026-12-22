# monkey-sking/ai-memory-hub

⭐ 23 · JavaScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/monkey-sking/ai-memory-hub) · [官网](https://amh-hub.app.workbuddy.host/) · 个人维护 · 中文 README

**为多 AI 编码工具提供本地共享记忆与协作层**

面向同时运行多个 AI 编码 CLI（Claude Code、Codex、Gemini CLI 等）的开发者：各工具默认彼此不共享上下文，AMH 提供一个本地目录下的共享账本，所有 agent 读写同一份记忆、消息与任务。机制包括 SQLite FTS5 全文检索（支持 CJK）、跨工具消息线程（Agent Radio）、带状态流转的共享任务队列、多角色工作流、派发前置的策略审批门与本地 React 仪表盘。数据为纯 UTF-8 JSONL，全部存于 ~/.ai-memory，无云端。检索基于 FTS5/BM25，对零词面重叠的改写查询召回有限，README 建议此类需求搭配向量层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多工具共享记忆账本 + SQLite FTS5 全文检索（含 CJK）
- Agent Radio 跨工具消息线程与共享任务队列（open→done 状态流转）
- 本地 React 仪表盘与 CLI 派发（可选隔离 git worktree）
- 敏感凭据拦截与 SQLite↔JSONL 漂移校验/重建

## 适用场景

- 在多个 AI 编码 CLI 之间延续上下文，避免每次重复说明
- 让多个 agent 通过共享任务队列分工协作
- 本地留存跨工具的决策与学习记录，可 grep/jq 查询

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One shared memory and coordination layer for every AI coding tool you run.**
> L30: AMH is a local-first ledger + coordination bus that sits *under* your AI tools.
> L136: Claude Code · Codex · Gemini CLI · Antigravity (`agy`) · opencode · MiMo Code · Marvis · QClaw · OpenClaw · WorkBu

## 星数曲线

```mermaid
xychart-beta
    title "monkey-sking/ai-memory-hub 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-09", "2026-12-22"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-23 22 → 2026-12-22 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9a609db220ed` · [字段定义](../../DATASET.md)*
