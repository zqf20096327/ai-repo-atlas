# electricsheephq/lcm-x

⭐ 901 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供无损记忆与上下文引擎的插件**

LCM-X 是 Hermes Agent 的插件式上下文引擎，用 SQLite 本地存储保留每一轮原始消息，替代一次性压缩：旧上下文压缩为深度感知的摘要节点并组成层级 DAG，活跃提示保持有界，agent 可通过 16 个 lcm_* 工具检索、检视与展开被压缩内容。默认本地路径无需 API key；可选云嵌入、Voyage 重排与 OpenAI 兼容/Ollama 后端需配置密钥。通过 hermes plugins install 安装，要求 Hermes ≥0.21.3 与 Python 3.11+；另有面向 Claude Code 的独立发行包。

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

- SQLite 本地消息存储 + 摘要 DAG，替代一次性有损压缩
- 16 个 recall/诊断工具（lcm_grep、lcm_recall、lcm_expand 等）供 agent 钻取历史
- 敏感信息脱敏、大 payload 外部化、时间维度汇总等默认或可选机制
- 附 OmniMemEval 多项基准结果与配置、证据披露文档

## 适用场景

- 长会话 agent 需要回溯被压缩掉的早期消息细节
- 本地运行 Hermes 时给 agent 加可检索的无损记忆
- 为 Claude Code 会话建立独立的无损记忆存储

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lossless memory for Hermes Agent: every turn kept in a local store, not compacted away, and searchable by your agent
> L16: hermes plugins install hermes-lcm-x --enable
> L80: LCM-X replaces one-shot active-context compression with a SQLite-backed,

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 91 --> 974
    line [164, 166, 171, 175, 177, 178, 183, 186, 226, 677, 794, 829, 859, 870, 872, 874, 880, 883, 889, 895, 898, 901]
```

2026-11-17 164 → 2026-12-16 901（+737）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `30357aa1d0c9` · [字段定义](../../DATASET.md)*
