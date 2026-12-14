# electricsheephq/lcm-x

⭐ 895 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**Hermes Agent 的无损记忆插件：保留每轮原文供检索**

以 Hermes Agent 插件形式安装的上下文引擎：将压缩前的原始消息持久化到本地 SQLite 存储（含 FTS），把旧上下文压缩为深度感知的摘要节点并组织成分层 DAG，同时提供 lcm_grep、lcm_recall、lcm_status 等一组召回工具，让 agent 在压缩后按页检索、展开原始内容而非一次性灌入提示词。默认本地运行无需 API key；云端嵌入与 Voyage 重排为可选项。要求 Hermes 0.21.3+ 与 Python 3.11+。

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

- SQLite 消息存储在压缩前保留原始消息，摘要保留来源谱系
- 摘要 DAG 与有界分页恢复，agent 通过 13-16 个工具检索压缩内容
- 默认本地 FastEmbed 语义检索，可选 Voyage/OpenAI 兼容/Ollama 嵌入
- 敏感模式脱敏、会话忽略、大载荷外置等控制项（默认关闭/按需开启）

## 适用场景

- 长会话中让 agent 在压缩后仍能查回早期原始消息
- 按来源谱系检索并展开被摘要的历史内容
- 对外发嵌入内容做敏感信息脱敏控制

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L80: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L121: 1. **Persists messages** in a plugin-local SQLite store with FTS metadata.
> L126: 5. **Provides recall tools** so agents can search, inspect, and expand compacted

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 21 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 79 --> 969
    line [153, 164, 166, 171, 175, 177, 178, 183, 186, 226, 677, 794, 829, 859, 870, 872, 874, 880, 883, 889, 895]
```

2026-11-15 153 → 2026-12-14 895（+742）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `1af6e7ba6b58` · [字段定义](../../DATASET.md)*
