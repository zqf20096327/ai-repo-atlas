# electricsheephq/lcm-x

⭐ 880 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供本地无损记忆的上下文引擎插件**

以 Hermes 插件形式安装的上下文引擎，用插件本地 SQLite 存储（含 FTS）保存每轮原始消息，替代一次性压缩；历史被压缩为层次化摘要 DAG，活动提示由系统提示、高价值摘要与受保护的最新尾部组装，并提供 lcm_grep/lcm_recall/lcm_status 等检索工具供 agent 在压缩后回取精确内容。默认本地运行无需 API key，可选云嵌入与 Voyage 重排使用 provider key。要求 Hermes >= 0.21.3，MIT 许可。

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

- SQLite 无损消息存储 + 层次化摘要 DAG，原始消息可分页恢复
- 16 个 agent 检索/诊断工具（默认运行时广告 13 个）
- 本地 FastEmbed 语义检索，可选 Voyage/OpenAI 兼容/Ollama 后端
- 敏感模式脱敏与大 payload 外部化控制

## 适用场景

- Hermes Agent 长会话中压缩后仍需回取精确历史细节
- 本地保存完整对话记录且不送云端
- 为 agent 会话构建可检索的长期记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: hermes plugins install hermes-lcm-x --enable
> L80: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L121: 1. **Persists messages** in a plugin-local SQLite store with FTS metadata.

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 23 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 47 --> 955
    line [122, 125, 129, 130, 143, 153, 164, 166, 171, 175, 177, 178, 183, 186, 226, 677, 794, 829, 859, 870, 872, 874, 880]
```

2026-11-10 122 → 2026-12-09 880（+758）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `dd732af77605` · [字段定义](../../DATASET.md)*
