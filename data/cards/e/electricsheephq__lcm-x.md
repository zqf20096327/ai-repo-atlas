# electricsheephq/lcm-x

⭐ 935 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供无损本地记忆的上下文引擎插件**

以 Hermes Agent 插件形式安装的上下文引擎，用 SQLite 本地存储保留每轮原始消息，将压缩后的历史组织成深度感知的摘要 DAG，保持活动提示有界的同时通过 13 个 recall 工具（lcm_grep/lcm_recall/lcm_expand 等）让 agent 可检索与展开被压缩内容。支持 FastEmbed 本地语义检索及 Voyage/OpenAI 兼容/Ollama 后端、敏感模式脱敏（默认关闭）、大载荷外置与时间维度记忆汇总。默认本地设置无需 API key；要求 Hermes >= 1.0.3，v0.24.0 起插件改名 breaking change。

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

- SQLite 本地消息存储 + FTS 元数据，压缩前保留原始消息
- 摘要 DAG 与受保护新鲜尾部（默认最后 24 条）组装活动上下文
- 13 个 agent recall 工具与来源谱系过滤检索
- 可选 FastEmbed 本地/Voyage/OpenAI 兼容/Ollama 语义检索与 Voyage 重排

## 适用场景

- 长对话中让 agent 事后检索已被压缩的原始消息
- 管理超长工具输出的上下文预算
- 本地化部署且不想丢消息的 Hermes agent 会话记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: hermes plugins install hermes-lcm-x --enable
> L84: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L149: - **Agent tools** - `lcm_grep`, `lcm_recall`, `lcm_compute`, `lcm_compile_evidence`, `lcm_evidence_pack`, `lcm_rec

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 819 --> 945
    line [829, 859, 870, 872, 874, 880, 883, 889, 895, 898, 901, 904, 905, 908, 909, 910, 914, 916, 918, 920, 924, 923, 931, 935, 935]
```

2026-12-03 829 → 2027-01-02 935（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `541b0b2688e3` · [字段定义](../../DATASET.md)*
