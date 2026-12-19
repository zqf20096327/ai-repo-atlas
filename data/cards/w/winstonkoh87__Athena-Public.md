# winstonkoh87/Athena-Public

⭐ 662 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/winstonkoh87/Athena-Public) · [官网](https://winstonkoh87.com/athena/) · 个人维护

**为 AI 编码代理提供本地持久记忆与治理层的工具**

以本地 Markdown/JSONL 文件存储状态的工具集，将记忆、问题框架与决策层放在用户磁盘上，通过 /start、/end 等命令在 IDE 的 AI 聊天面板中恢复与保存会话上下文。以 Python SDK 形式提供，含两个 MCP 服务器，提供混合检索（BM25 FTS5 + pgvector + ONNX 重排）、决策筛查（MCDA、Kelly、Brier 校准）、对抗推演引擎与 PreToolUse 治理钩子。README 以分级表区分 code-enforced 与 partial 的声明，部分能力标注为 N=1 证据或 partial。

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

- 本地 Markdown/JSONL 持久记忆，git 可版本化，可跨 IDE 迁移
- 提供两个 MCP 服务器（athena.mcp_server 与 duckdb_mcp_server）
- 混合检索：5 通道 RRF 融合 + ONNX mini-batch 重排，含 local/auto/always 路由
- README 用 Epistemic Status 表区分 code-enforced/partial/aspirational 各机制状态

## 适用场景

- 让 AI 编码助手在新会话中恢复上次的任务与项目约束
- 对 AI 代理执行的高风险命令做阻断式治理
- 在 IDE 内对决策做定量筛查并生成可校验回执

## 场景标签

`提示工程` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Local-first memory, decision engine, and governance harness for AI agents — portable across any IDE.**

## 星数曲线

```mermaid
xychart-beta
    title "winstonkoh87/Athena-Public 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 627 --> 665
    line [630, 648, 649, 652, 654, 655, 656, 658, 659, 658, 657, 659, 662, 662]
```

2026-11-20 630 → 2026-12-19 662（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eab69a8e6546` · [字段定义](../../DATASET.md)*
