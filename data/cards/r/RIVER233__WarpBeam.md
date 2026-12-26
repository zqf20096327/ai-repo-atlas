# RIVER233/WarpBeam

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/RIVER233/WarpBeam) · 个人维护 · 中文 README

**本地 SQLite 证据数据库：让 AI 引用可溯源到版本化原文**

面向人员与 AI agent 的本地优先 SQLite 证据库：将声明绑定到特定修订版本中的原文段落，保留条件与异议证据，在 SQLite 内实现按读者授权隔离，修订变更时标记受影响的结论供复核。零运行时依赖，提供 MCP stdio、Python SDK、CLI 与单用户 HTTP 四种访问方式；摄入阶段零 LLM 调用，可选接入 MinerU/Docling 等解析器；定位为单机单写引擎，不适用于分布式写入或云多租户场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 修订钉扎引用：引用绑定 domain+doc_id+revision+sha256+chunk_id，修订不会静默重绑旧声明
- 按读者的零泄漏 FTS5 隔离，隔离性经对抗性 IDF 探针验证
- 零运行时依赖（可选 [pdf]），离线测试 357 项
- 支持 MCP stdio（Codex/Claude Code 等）与 Python SDK、CLI、回环 HTTP

## 适用场景

- 让 AI agent 的回答可溯源到具体版本段落
- API 规范或标准修订后复核哪些结论需重新审视
- 多读者场景下对受限文档做授权内检索
- 为本地技术文档库建立版本化引用与审计

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L9: **WarpBeam is a local-first, zero-dependency SQLite evidence database for people and AI agents.** It binds claims to
> L47: WarpBeam runs standalone with zero external services, or attaches as an **evidence, permission, and revision layer*
> L58: |**MCP hosts**|Ready-made setup for **Codex** (`agent setup codex`), **Antigravity**, **Claude Code / Desktop**, an

## 星数曲线

```mermaid
xychart-beta
    title "RIVER233/WarpBeam 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6164f4ee1f86` · [字段定义](../../DATASET.md)*
