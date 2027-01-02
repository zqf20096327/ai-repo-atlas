# kimseungdae/agent-longterm-context

⭐ 8 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kimseungdae/agent-longterm-context) · 个人维护

**给 AI agent 提供单文件 SQLite 长期记忆的 MCP 服务器与 CLI**

以 MCP 服务器（stdio）或 CLI 形式运行在 Node 22 内置 node:sqlite 上，为 AI agent 提供长期记忆：原始历史以 append-only 方式存储，检索采用 SQLite FTS5 BM25 与稀有词权重融合的词法排序，其上维护通过 ADD/UPDATE/CONFIRM/REJECT 等原子操作更新的当前理解状态，并区分用户确认与 agent 推断的条目。存取无 LLM 调用、无嵌入、零 npm 依赖。作者报告在 LongMemEval-S 上配合 Claude Haiku 达到 92.6%，并自行标注了基准误差与词法检索等局限。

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

- 无 LLM 调用、无嵌入的词法检索记忆（BM25 + 稀有词权重 RRF 融合）
- 用户账本（ledger）按日期序展示完整会话并列出未纳入预算的内容
- confirmed/inferred 状态分离、版本化变更与任意历史状态可重建
- 作为 MCP 服务器与 CLI 提供，零 npm 依赖，单一 SQLite 文件

## 适用场景

- 为编码 agent 接入跨会话的长期记忆
- 对话历史超出上下文窗口时检索用户过往记录
- 按 confirmed/inferred 区分维护用户的指令状态

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: It runs as an MCP server (stdio) or a CLI on Node 22's built-in `node:sqlite`. Raw history is stored append-only and
> L20: - **Nothing to run.** One SQLite file per bank, Node 22's built-in `node:sqlite`, zero npm dependencies, no server 

## 星数曲线

```mermaid
xychart-beta
    title "kimseungdae/agent-longterm-context 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 6, 7, 8, 8]
```

2026-12-09 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `ba71376ca2bb` · [字段定义](../../DATASET.md)*
