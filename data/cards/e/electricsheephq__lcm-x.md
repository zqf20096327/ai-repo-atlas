# electricsheephq/lcm-x

⭐ 870 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供本地无损记忆的上下文引擎插件**

LCM-X 是 Hermes Agent 的插件，以 SQLite 存储每轮原始消息并构建层级摘要 DAG，替代一次性压缩的有损上下文；提供 16 个召回工具（lcm_grep、lcm_recall 等）供 agent 在压缩后检索原文。默认本地运行无需 API key，可选云端嵌入与 Voyage 重排；含敏感信息脱敏、会话过滤、大负载外置与诊断命令。需 Hermes ≥ 0.21.3，v0.24.0 起插件更名为 hermes-lcm-x，为破坏性变更。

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

- SQLite + FTS 保存原始消息，压缩后可分页恢复
- 层级摘要 DAG 与来源谱系过滤检索
- 16 个 lcm_* 召回/诊断工具与 /lcm 命令
- 另有面向 Claude Code 的独立发行包

## 适用场景

- 让 Hermes Agent 长会话不丢失早期对话细节
- 在上下文压缩后让 agent 主动检索历史原文
- 对存储内容做敏感密钥脱敏与会话忽略控制

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lossless memory for Hermes Agent: every turn kept in a local store, not compacted away, and searchable by your agent
> L80: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L146: - **Agent tools** - `lcm_grep`, `lcm_recall`, `lcm_query_state`, `lcm_compute`, `lcm_compile_evidence`, `lcm_evide

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 20 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 48 --> 944
    line [122, 125, 129, 130, 143, 153, 164, 166, 171, 175, 177, 178, 183, 186, 226, 677, 794, 829, 859, 870]
```

2026-11-10 122 → 2026-12-05 870（+748）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `f57029681767` · [字段定义](../../DATASET.md)*
