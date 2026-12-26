# electricsheephq/lcm-x

⭐ 920 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供本地无损记忆的上下文引擎插件**

以 Hermes 插件形式安装的上下文引擎，用 SQLite + FTS 本地存储保存每轮原始消息，将旧上下文压缩为深度感知的摘要 DAG，并通过 13-16 个 lcm_* 工具让 agent 在压缩后仍可分页检索、展开与溯源。默认本地 FastEmbed 无需 API key，可选 Voyage/OpenAI 兼容/Ollama 嵌入。另有面向 Claude Code 的独立版本，从 release 资产下载安装。部分删除功能为 opt-in，v0.24.0 起为破坏性更名。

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

- SQLite + FTS 消息存储，原始消息在压缩前持久化
- 摘要 DAG 与 protected fresh tail 组装活跃上下文
- lcm_grep/lcm_recall/lcm_expand 等召回工具供 agent 分页检索
- 可选云端嵌入、敏感模式脱敏（默认关闭）

## 适用场景

- 长会话中让 Hermes Agent 压缩后仍能取回原始消息
- 为 agent 会话建立可检索的本地历史记忆
- Claude Code 用户在 macOS/Linux 上保留完整会话记录

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lossless memory for Hermes Agent: every turn kept in a local store, not compacted away, and searchable by your agent
> L17: hermes config set context.engine lcm-x
> L84: LCM-X replaces one-shot active-context compression with a SQLite-backed,

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 113 --> 993
    line [186, 226, 677, 794, 829, 859, 870, 872, 874, 880, 883, 889, 895, 898, 901, 904, 905, 908, 909, 910, 914, 916, 918, 920]
```

2026-11-27 186 → 2026-12-26 920（+734）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `739a4ded9193` · [字段定义](../../DATASET.md)*
