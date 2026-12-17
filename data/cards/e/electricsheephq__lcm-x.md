# electricsheephq/lcm-x

⭐ 905 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**Hermes Agent 的无损记忆插件：保留每轮原始消息并可检索**

作为 Hermes Agent 的上下文引擎插件运行，用 SQLite 存储保留原始消息，将旧上下文压缩为分层 DAG 摘要节点，同时保持活跃提示有界；提供 lcm_recall、lcm_grep、lcm_expand 等 13-16 个工具供 agent 在压缩后回查原文。默认本地运行无需 API key，可选云嵌入与 Voyage 重排需配置 provider key。要求 Hermes ≥1.0.3；v0.24.0 起插件改名为 hermes-lcm-x，属破坏性变更。压缩默认在回合线程执行，后台预处理默认关闭。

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

- SQLite 消息存储保留压缩前的原始消息
- 深度感知摘要 DAG 与溯源感知检索
- 五类以上召回工具支持有界分页回查
- 可选 FastEmbed 本地语义检索及 Voyage/OpenAI 兼容/Ollama 嵌入

## 适用场景

- 长会话中让 agent 回查已被压缩掉的历史细节
- 按会话 glob 模式忽略噪声会话或只读保留
- 在存储与摘要前对 API key、令牌等做敏感模式脱敏

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L80: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L126: 5. **Provides recall tools** so agents can search, inspect, and expand compacted
> L168: semantic/hybrid modes and explicit Voyage, OpenAI-compatible or Ollama options). See the

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 90 --> 978
    line [164, 166, 171, 175, 177, 178, 183, 186, 226, 677, 794, 829, 859, 870, 872, 874, 880, 883, 889, 895, 898, 901, 904]
```

2026-11-18 164 → 2026-12-17 904（+740）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3ee3f5906fb3` · [字段定义](../../DATASET.md)*
