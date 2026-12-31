# electricsheephq/lcm-x

⭐ 931 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供无损本地记忆的上下文引擎插件**

以 Hermes Agent 插件形式运行的上下文引擎，用 SQLite+FTS 本地存储保留每轮原始消息，替代一次性压缩：旧上下文压缩为深度感知的摘要节点并构建层次 DAG，活动提示由系统提示、高价值摘要与受保护的最近消息尾部组装；提供 13 个召回工具（lcm_recall、lcm_grep、lcm_status 等）供 agent 搜索与展开被压缩的内容。支持敏感信息脱敏、大负载外化、时间聚合与语义检索（FastEmbed 本地嵌入，可选 Voyage/OpenAI 兼容/Ollama）。默认无需 API key；另提供 macOS/Linux 下供 Claude Code 使用的独立版本。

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

- SQLite+FTS 本地存储保留全部原始消息，摘要 DAG 分层压缩
- 13 个 agent 召回工具：搜索、展开、取证、诊断（/lcm doctor）
- 敏感模式脱敏、消息忽略模式等隐私控制（默认关闭、可配置）
- 本地 FastEmbed 语义检索，可选 Voyage/OpenAI 兼容/Ollama 后端

## 适用场景

- 长对话场景下保持 Hermes Agent 完整历史可检索
- 为 Claude Code 会话建立本地无损记忆库
- 需要在压缩前脱敏 API key 等敏感信息
- 对被压缩内容做证据级溯源与展开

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 652 --> 956
    line [677, 794, 829, 859, 870, 872, 874, 880, 883, 889, 895, 898, 901, 904, 905, 908, 909, 910, 914, 916, 918, 920, 924, 923, 931]
```

2026-12-01 677 → 2026-12-31 931（+254）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `12e7206cfcb5` · [字段定义](../../DATASET.md)*
