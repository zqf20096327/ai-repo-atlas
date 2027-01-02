# winstonkoh87/Athena-Public

⭐ 665 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/winstonkoh87/Athena-Public) · [官网](https://winstonkoh87.com/athena/) · 个人维护

**给 AI 编码代理提供本地持久记忆与治理机制的 Python 工具**

Athena 将 LLM 的记忆、问题框架与决策层移到用户本机，以 Markdown 与 JSONL 文件存储并可用 git 管理，通过 /start、/end 等命令在 IDE 的 AI 聊天面板中恢复与保存会话状态。提供 Python SDK 与两个 MCP 服务器：混合检索（BM25 FTS5 + pgvector + ONNX 重排）、记忆生命周期与污点隔离、MCDA 决策筛查（Kelly、Monte Carlo、Brier 校准）、对抗兵棋推演、DuckDB 本地 SQL 分析，以及 hook 形式的运行时治理（阻断破坏性命令与密钥泄露）。面向在 Claude Code、Antigravity、Cursor、Gemini CLI、VS Code 中使用 AI 编码助手的开发者。另提供无代码的 3 文件 starter 供纯网页聊天使用。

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

- 本地 Markdown/JSONL 持久记忆，可在多个 IDE/模型间迁移
- 两个 MCP 服务器：smart_search/context_gate 与 DuckDB 查询
- 三种运行模式（Sniper/MinMax/MaxMax）对应不同 token 预算与检索策略
- README 以 Epistemic Status 表区分 code-enforced/code-available/partial/aspirational

## 适用场景

- 让新会话自动恢复上次的任务、架构决策与代码不变量
- 对高风险决策跑 MCDA 筛查与 Blue vs Red 兵棋推演
- 用 hook 阻断 rm -rf、force-push 等破坏性命令与密钥外泄

## 场景标签

`编码 Agent` `知识库管理` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L3: **Local-first memory, decision engine, and governance harness for AI agents — portable across any IDE.**
> L34: Athena moves the **memory, problem-framing, and decision layer to your machine**: plain Markdown and JSONL ledgers 
> L81: Athena is not just a prompt pack — it ships executable Python engines and two Model Context Protocol (MCP) servers 

## 星数曲线

```mermaid
xychart-beta
    title "winstonkoh87/Athena-Public 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 655 --> 666
    line [656, 658, 659, 658, 657, 659, 662, 663, 664, 665, 665]
```

2026-12-04 656 → 2027-01-02 665（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5c904122fa0d` · [字段定义](../../DATASET.md)*
