# electricsheephq/lcm-x

⭐ 908 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供无损本地记忆的上下文引擎插件**

以 Hermes 插件形式安装，将一次性压缩替换为基于 SQLite 与摘要 DAG 的上下文引擎：保留原始消息、分层摘要、维护有界活跃上下文，并暴露 lcm_recall/lcm_grep 等召回工具供 agent 检索被压缩内容。默认本地运行无需 API key，可选云嵌入与 Voyage 重排序。另有面向 Claude Code 的独立发行版。要求 Hermes ≥ 1.0.3（v0.33.0 起）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite 消息存储 + 层次化摘要 DAG，原始消息可分页恢复
- 13-16 个 agent 召回/诊断工具（lcm_recall、lcm_grep、lcm_doctor 等）
- 语义检索：内置 FastEmbed 本地嵌入，可选 Voyage、OpenAI 兼容或 Ollama
- 敏感模式脱敏、大负载外置、会话忽略等控制项（默认关闭）

## 适用场景

- Hermes Agent 长会话中保留并检索完整历史对话
- 让 agent 在压缩后仍能下钻到原始消息与证据
- 为 Claude Code 会话建立本地无损记忆存储

## 场景标签

`编码 Agent` `Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lossless memory for Hermes Agent: every turn kept in a local store, not compacted away, and searchable by your agent
> L80: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L146: - **Agent tools** - `lcm_grep`, `lcm_recall`, `lcm_query_state`, `lcm_compute`, `lcm_compile_evidence`, `lcm_evide

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 98 --> 978
    line [171, 175, 177, 178, 183, 186, 226, 677, 794, 829, 859, 870, 872, 874, 880, 883, 889, 895, 898, 901, 904, 905, 905]
```

2026-11-20 171 → 2026-12-19 905（+734）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `ef89674c6a26` · [字段定义](../../DATASET.md)*
