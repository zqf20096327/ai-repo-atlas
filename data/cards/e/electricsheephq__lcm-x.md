# electricsheephq/lcm-x

⭐ 905 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**Hermes Agent 的无损上下文记忆插件：本地保存每轮对话并可检索**

以 Hermes 插件形式安装的上下文引擎，将一次性压缩替换为 SQLite 存储加 DAG 摘要的机制：原始消息持久化在插件本地库中，旧上下文折叠为分层摘要节点，代理可通过一组 lcm_* 工具搜索、检视和展开被压缩的内容。提供 FTS 元数据、语义检索（本地 FastEmbed 或可选 Voyage/OpenAI 兼容/Ollama）、敏感信息脱敏、大载荷外置与诊断命令。要求 Hermes 1.0.3+，默认本地路径无需 API key。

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

- SQLite 原始消息存储 + 分层摘要 DAG 的上下文引擎
- 16 个声明工具（默认广播 13 个）供代理检索压缩前内容
- 本地 FastEmbed 语义检索，可选 Voyage/OpenAI 兼容/Ollama
- 敏感模式脱敏、载荷外置、备份优先的修复路径

## 适用场景

- 长会话中让代理找回早期被压缩的对话细节
- 按 glob 模式忽略噪声会话或设为只读
- 压缩前脱敏 API key、bearer token 等敏感信息

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lossless memory for Hermes Agent: every turn kept in a local store, not compacted away, and searchable by your agent
> L80: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L121: 1. **Persists messages** in a plugin-local SQLite store with FTS metadata.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `93c2dc20f06e` · [字段定义](../../DATASET.md)*
