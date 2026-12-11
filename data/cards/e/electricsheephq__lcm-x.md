# electricsheephq/lcm-x

⭐ 883 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供本地无损记忆的上下文引擎插件**

作为 Hermes Agent 插件运行的 SQLite 上下文引擎，将每轮原始消息持久化到本地库，替代一次性压缩；把旧上下文收敛为层级摘要 DAG，保持活跃提示有界，并提供 13-16 个召回工具（lcm_recall、lcm_grep、lcm_expand 等）供 agent 检索、下钻被压缩内容。默认本地路径无需 API key，可选云嵌入与 Voyage 重排；支持敏感模式脱敏、会话忽略模式与大负载外置。通过 hermes CLI 安装，要求 Hermes >= 0.21.3。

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

- SQLite 本地存储保存全部原始消息，摘要保留源谱系
- 层级摘要 DAG 与有界分页恢复机制
- 13-16 个 agent 召回/诊断工具（清单化声明）
- 本地 FastEmbed 语义检索，可选 Voyage/OpenAI 兼容/Ollama

## 适用场景

- 长会话 agent 压缩后仍需精确回溯早期消息
- 多会话记忆的时间性汇总与自然时间召回
- 本地存储敏感对话，脱敏后再上云嵌入

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L80: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L146: - **Agent tools** - `lcm_grep`, `lcm_recall`, `lcm_query_state`, `lcm_compute`, `lcm_compile_evidence`, `lcm_evide
> L168: semantic/hybrid modes and explicit Voyage, OpenAI-compatible or Ollama options). See the

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 54 --> 958
    line [129, 130, 143, 153, 164, 166, 171, 175, 177, 178, 183, 186, 226, 677, 794, 829, 859, 870, 872, 874, 880, 883, 883]
```

2026-11-12 129 → 2026-12-11 883（+754）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `76659cb4f230` · [字段定义](../../DATASET.md)*
