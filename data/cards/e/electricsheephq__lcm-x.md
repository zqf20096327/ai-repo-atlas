# electricsheephq/lcm-x

⭐ 914 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供本地无损记忆与可召回上下文的插件**

LCM-X 是 Hermes Agent 的上下文引擎插件，用 SQLite 存储每轮原始消息，替代一次性压缩：旧上下文折叠为深度感知的摘要节点并组织成层级 DAG，活跃提示保持有界，agent 通过 lcm_recall/lcm_grep 等 13-16 个召回工具分页检索压缩前内容。默认本地运行无需 API key；可选云端嵌入与 Voyage 重排序需配置 provider key。另为 Claude Code 提供独立发行包，将其会话捕获进本地无损存储。要求 Hermes 1.0.3+。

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

- SQLite+FFTS 消息存储，原始消息在压缩前持久化、可分页恢复
- 层级摘要 DAG 与源血缘（source lineage）检索
- 13-16 个 agent 召回/诊断工具（lcm_recall、lcm_grep、lcm_doctor 等）
- 本地 FastEmbed 语义召回，可选 Voyage/OpenAI 兼容/Ollama 后端

## 适用场景

- 长会话 agent 需要找回被压缩掉的早期对话细节
- Hermes Agent 用户配置无损上下文引擎
- Claude Code 用户在本地保存并检索历史会话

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
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 105 --> 987
    line [178, 183, 186, 226, 677, 794, 829, 859, 870, 872, 874, 880, 883, 889, 895, 898, 901, 904, 905, 908, 909, 910, 914]
```

2026-11-24 178 → 2026-12-23 914（+736）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `6de48cbdb434` · [字段定义](../../DATASET.md)*
