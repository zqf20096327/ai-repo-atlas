# electricsheephq/lcm-x

⭐ 916 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**Hermes Agent 的无损记忆插件：保留每轮并供检索**

以 Hermes 插件形式提供的 SQLite 上下文引擎，替代一次性压缩：原始消息存入带 FTS 的插件本地库，旧上下文压成深度感知摘要节点并汇总为层次化 DAG，活动提示由系统提示、高价值摘要与受保护的新近尾部组成，并提供 13-16 个召回工具（lcm_grep/lcm_recall 等）供 agent 检索被压缩内容。默认本地运行无需 API key；云端嵌入、Voyage 重排为可选。要求 Hermes >= 1.0.3，v0.24.0 起插件改名属破坏性变更。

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
- 层次化摘要 DAG 与有界分页恢复，不将全部内容塞入提示
- 16 个声明工具（默认运行时通告 13 个）用于检索、检查与诊断
- 语义检索：内置 FastEmbed 本地召回，可选 Voyage、OpenAI 兼容或 Ollama

## 适用场景

- 长会话 agent 需要在上下文压缩后仍能取回原始消息细节
- 为 Hermes Agent 配置可检索的无损会话记忆
- 用 glob 模式忽略噪声会话或保护只读会话
- 对 API 密钥等敏感内容做入库前可选脱敏

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lossless memory for Hermes Agent: every turn kept in a local store, not compacted away, and searchable by your agent
> L80: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L121: 1. **Persists messages** in a plugin-local SQLite store with FTS metadata.
> L126: 5. **Provides recall tools** so agents can search, inspect, and expand compacted

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 105 --> 989
    line [178, 183, 186, 226, 677, 794, 829, 859, 870, 872, 874, 880, 883, 889, 895, 898, 901, 904, 905, 908, 909, 910, 914, 916]
```

2026-11-25 178 → 2026-12-24 916（+738）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `79e360b56cda` · [字段定义](../../DATASET.md)*
