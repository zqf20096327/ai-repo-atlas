# hsuanshao/TeamAgentMemory

⭐ 41 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/hsuanshao/TeamAgentMemory) · 个人维护 · 中文 README

**自托管团队级 AI agent 长期记忆服务（Rust）**

用 Rust 编写的自托管记忆服务，为在团队中协作的 agent（Claude Code、Codex、Antigravity、Hermes 及任意 MCP 客户端）提供跨会话的持久记忆。捕获每次对话并在后台蒸馏为 L0→L3 分层结构（对话、事实、场景、persona），召回采用 BM25+向量混合检索与 RRF 融合；按部门/团队/成员做隔离，个人对话保持私有，agent 学到的知识在使用者间共享。存储支持 SQLite 或 PostgreSQL(pgvector)，LLM 端点可为任意 OpenAI 兼容 API 或本地 CLI，部署走 Docker 与 install.sh。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- L0→L3 分层记忆：对话→事实→场景→persona 后台异步蒸馏
- BM25+向量+RRF 混合召回，中文 FTS5 使用 CJK bigram 分词
- 部门/团队/成员/agent 四级隔离与授权层，共享与私有可配置
- amem CLI 通过 hooks 接入 Claude Code/Codex 等并以 MCP 提供召回

## 适用场景

- 为团队协作的 AI agent 建立跨会话共享的长期记忆
- 保持成员个人对话私有同时沉淀团队共同知识
- 内网自托管部署记忆与蒸馏模型，数据不出内部网络

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Self-hosted long-term memory for teams that work with AI agents.** AgentMemory gives Claude Code, Codex, Antigrav
> L46: - **Memory that compounds.** Raw turns (L0) are distilled into facts (L1), consolidated into scenes (L2) and summar
> L51: - **One client for every agent.** The `amem` CLI plugs into Claude Code, Codex, Antigravity and Hermes hooks, and s

## 星数曲线

```mermaid
xychart-beta
    title "hsuanshao/TeamAgentMemory 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-12-03 39 → 2027-01-01 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `01047bd7c6a7` · [字段定义](../../DATASET.md)*
