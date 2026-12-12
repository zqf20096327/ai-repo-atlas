# electricsheephq/lcm-x

⭐ 889 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供无损本地记忆的上下文引擎插件**

LCM-X 是 Hermes Agent 的插件形式上下文引擎：用 SQLite 保存每轮原始消息，将压缩掉的历史组织成层次化摘要 DAG，并提供一组召回工具让 agent 在压缩后检索、展开原文，保持活动提示词有界。默认本地运行无需 API key；可选云端 embedding、Voyage 重排、OpenAI 兼容或 Ollama 后端。以 `hermes plugins install` 安装，要求 Hermes >= 0.21.3；v0.24.0 起插件与引擎改名，属破坏性变更。敏感信息脱敏等删除类功能默认关闭。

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

- SQLite + FTS 本地存储保存全部原始消息，不随压缩丢弃
- 深度感知摘要 DAG 与来源谱系检索（source-aware retrieval）
- 16 个声明工具（默认运行时暴露 13 个）用于检索/展开/诊断
- 敏感模式脱敏、消息忽略模式均为默认关闭的可选项

## 适用场景

- 让长期运行的 agent 会话在压缩后仍能找回原始细节
- 按 glob 模式忽略嘈杂会话或将会话设为只读存储
- 通过 day/week/month 汇总与自然时间召回做时间性记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lossless memory for Hermes Agent: every turn kept in a local store, not compacted away, and searchable by your agent
> L80: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L16: hermes plugins install hermes-lcm-x --enable

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 22 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 55 --> 958
    line [130, 143, 153, 164, 166, 171, 175, 177, 178, 183, 186, 226, 677, 794, 829, 859, 870, 872, 874, 880, 883, 883]
```

2026-11-13 130 → 2026-12-12 883（+753）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `2018d0876e0d` · [字段定义](../../DATASET.md)*
