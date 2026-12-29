# electricsheephq/lcm-x

⭐ 923 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 个人维护

**给 Hermes Agent 提供本地无损记忆的上下文引擎插件**

以 Hermes 插件形式安装的上下文引擎，用本地 SQLite 存储（带 FTS）保留每一轮原始消息，替代一次性压缩：旧上下文压成深度感知的摘要节点并归入层级 DAG，活动提示保持有界，agent 通过一组 lcm_* 工具检索、下钻、展开被压缩内容。支持敏感信息脱敏、会话忽略规则、超大载荷外置与备份式修复；本地默认路径无需 API key，云端 embedding/rerank 为可选项。需要 Hermes >= 1.0.3。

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

- SQLite 本地消息存储 + 层级摘要 DAG，原始消息可分页恢复
- 16 个声明的 agent 工具（lcm_grep/lcm_recall/lcm_expand 等，默认运行时暴露 13 个）
- 本地 FastEmbed 语义检索，可选 Voyage、OpenAI 兼容或 Ollama 后端
- 敏感模式脱敏、会话 glob 控制、/lcm 诊断与备份优先修复

## 适用场景

- 长会话 agent 需要回溯早期被压缩掉的原始对话细节
- 本地保存 Hermes 会话记忆且不依赖云端 API key
- 控制超大工具输出挤占上下文预算的场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: hermes plugins install hermes-lcm-x --enable
> L84: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L130: 5. **Provides recall tools** so agents can search, inspect, and expand compacted

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 25 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 653 --> 948
    line [677, 794, 829, 859, 870, 872, 874, 880, 883, 889, 895, 898, 901, 904, 905, 908, 909, 910, 914, 916, 918, 920, 924, 923, 923]
```

2026-11-30 677 → 2026-12-29 923（+246）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `78b951cbb84b` · [字段定义](../../DATASET.md)*
