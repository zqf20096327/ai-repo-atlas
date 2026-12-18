# electricsheephq/lcm-x

⭐ 905 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供无损本地记忆与可检索上下文的插件**

LCM-X 是 Hermes Agent 的上下文引擎插件，用本地 SQLite 存储保留全部原始消息，将旧上下文压缩为层次化摘要 DAG，并提供一组召回工具（lcm_grep、lcm_recall、lcm_expand 等）让 agent 在压缩后仍能检索精确细节。默认本地运行无需 API key，语义检索默认用进程内 FastEmbed，可选 Voyage、OpenAI 兼容或 Ollama 后端。要求 Hermes ≥1.0.3；另有面向 Claude Code 的独立发布版本。敏感信息脱敏与消息忽略等删除功能默认关闭。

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

- SQLite + FTS 本地存储保留原始消息，摘要形成层次化 DAG
- 16 个声明工具中的 13 个默认提供给 agent 做检索与下钻
- 默认本地 FastEmbed 语义检索，可选 Voyage/OpenAI 兼容/Ollama 后端
- 默认无需 API key；敏感模式脱敏、消息忽略均为 opt-in

## 适用场景

- 长会话 agent 压缩后仍需回溯原始消息细节
- 多会话记忆按日/周/月汇总并按自然时间召回
- 需要大体积工具输出外置并在之后展开的场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lossless memory for Hermes Agent: every turn kept in a local store, not compacted away, and searchable by your agent
> L16: hermes plugins install hermes-lcm-x --enable
> L80: LCM-X replaces one-shot active-context compression with a SQLite-backed,

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 93 --> 978
    line [166, 171, 175, 177, 178, 183, 186, 226, 677, 794, 829, 859, 870, 872, 874, 880, 883, 889, 895, 898, 901, 904, 905]
```

2026-11-19 166 → 2026-12-18 905（+739）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `af2a8e9c14b8` · [字段定义](../../DATASET.md)*
