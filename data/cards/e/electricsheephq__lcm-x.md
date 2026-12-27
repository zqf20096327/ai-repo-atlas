# electricsheephq/lcm-x

⭐ 924 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供本地无损记忆的上下文引擎插件**

以 Hermes 插件形式安装的 SQLite 上下文引擎：将每轮原始消息持久化到本地存储，把旧上下文压缩为层级摘要 DAG，并保留受保护的新消息尾段；为 agent 提供 lcm_grep/lcm_recall 等 13-16 个检索工具，可在压缩后按来源谱系回查原文。默认本地运行无需 API key；云嵌入、Voyage 重排、语义检索为可选配置。要求 Hermes >= 1.0.3，v0.24.0 起插件更名，对旧安装是破坏性变更。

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

- SQLite + FTS 本地存储保存原始消息，压缩后仍可分页恢复
- 层级摘要 DAG 组装活跃上下文，保留来源谱系
- 13-16 个 agent 检索工具（lcm_grep/lcm_recall/lcm_status 等）
- 敏感信息脱敏、会话忽略模式等控制项默认关闭

## 适用场景

- Hermes Agent 长会话中找回被压缩掉的早期细节
- 本地保留完整对话历史且不依赖云端
- 为 Claude Code 会话配套使用对应的 LCM-X 版本

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lossless memory for Hermes Agent: every turn kept in a local store, not compacted away, and searchable by your agent
> L16: hermes plugins install hermes-lcm-x --enable
> L84: LCM-X replaces one-shot active-context compression with a SQLite-backed,

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 113 --> 997
    line [186, 226, 677, 794, 829, 859, 870, 872, 874, 880, 883, 889, 895, 898, 901, 904, 905, 908, 909, 910, 914, 916, 918, 920, 924]
```

2026-11-28 186 → 2026-12-27 924（+738）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c7a9c44c5602` · [字段定义](../../DATASET.md)*
