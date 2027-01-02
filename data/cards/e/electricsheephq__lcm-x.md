# electricsheephq/lcm-x

⭐ 935 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供无损本地记忆与上下文引擎的插件**

以 Hermes Agent 插件形式安装（hermes plugins install），将一次性上下文压缩替换为基于 SQLite 与 FTS 的 DAG 上下文引擎：原始消息持久保存于本地存储，旧上下文压缩为层次化摘要节点，并提供 13 个召回工具（lcm_grep、lcm_recall、lcm_status 等）供 agent 搜索与展开被压缩内容。默认本地运行无需 API key，语义检索可选用 FastEmbed/Voyage/OpenAI 兼容/Ollama 后端。要求 Hermes >= 1.0.3。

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

- SQLite + FTS 本地消息存储，原始消息可分页恢复
- 层次化摘要 DAG 与 source-aware 检索
- 13 个 agent 召回工具（含 lcm_grep/lcm_recall/lcm_status）
- 另提供面向 Claude Code 的发行版与只读访问服务

## 适用场景

- 长会话中让 agent 保留并检索全部历史轮次
- 敏感信息（API key 等）入库前的可选脱敏控制
- 管理超大工具输出，避免挤占主提示词

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lossless memory for Hermes Agent: every turn kept in a local store, not compacted away, and searchable by your agent
> L16: hermes plugins install hermes-lcm-x --enable
> L84: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L91: The project name is **LCM-X**. From v0.24.0 the plugin is named

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 819 --> 945
    line [829, 859, 870, 872, 874, 880, 883, 889, 895, 898, 901, 904, 905, 908, 909, 910, 914, 916, 918, 920, 924, 923, 931, 935, 935]
```

2026-12-03 829 → 2027-01-02 935（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `309ac2211f08` · [字段定义](../../DATASET.md)*
