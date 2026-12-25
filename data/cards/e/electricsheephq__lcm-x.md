# electricsheephq/lcm-x

⭐ 918 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供本地无损记忆的上下文引擎插件**

以 Hermes Agent 插件形式安装，将其一次性压缩的上下文机制替换为基于 SQLite 与摘要 DAG 的上下文引擎：原始消息持久化在插件本地存储中，旧上下文压缩为深度感知的摘要节点并汇成分层 DAG，活跃提示由系统提示、高价值摘要与受保护的近期尾部组装，另提供 lcm_recall/lcm_grep 等检索工具供 agent 分页取回细节。默认本地运行无需 API key；云嵌入与 Voyage 重排为可选并使用已配置的 key。要求 Hermes >= 1.0.3。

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

- SQLite 消息存储 + 摘要 DAG 的有界上下文/无损召回机制
- 16 个（默认发现 13 个）lcm_* 工具供 agent 搜索与下钻
- 本地 FastEmbed 语义检索，另可选 Voyage、OpenAI 兼容或 Ollama 后端
- 敏感模式脱敏、消息忽略模式、会话过滤等默认关闭的可选丢弃控制

## 适用场景

- 长会话中让 agent 在压缩后仍能取回原始消息细节
- 为 Hermes Agent 配置可下钻的本地会话记忆
- 把 Claude Code 会话捕获到独立本地存储并复用同一套召回工具

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lossless memory for Hermes Agent: every turn kept in a local store, not compacted away, and searchable by your agent
> L82: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L128: 5. **Provides recall tools** so agents can search, inspect, and expand compacted

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 110 --> 991
    line [183, 186, 226, 677, 794, 829, 859, 870, 872, 874, 880, 883, 889, 895, 898, 901, 904, 905, 908, 909, 910, 914, 916, 918]
```

2026-11-26 183 → 2026-12-25 918（+735）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `3d26cbb8cfef` · [字段定义](../../DATASET.md)*
