# yantrikos/yantrikdb

⭐ 83 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/yantrikos/yantrikdb) · [官网](https://yantrikdb.com) · 个人维护

**给 AI agent 提供持久记忆引擎：衰减、矛盾检测与召回**

以嵌入式 Rust 库（含 Python 绑定）形式提供的认知记忆引擎，提供时间衰减、自主整合、矛盾检测、知识图谱与 HNSW 向量召回五种索引；配套 yantrikdb-server 提供 HTTP API、MCP server 与基于 openraft 的多节点集群。默认嵌入模型 potion-base-8M 首次运行下载并自托管，离线时回退到内置 64 维模型；README 附带可复现的基准测试命令与并发/完整性约束说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种索引：HNSW 向量、知识图谱、时间索引、衰减堆、KV 存储
- MCP 接入 Claude/Cursor/Windsurf/Copilot，pip install 后免提示词自动回忆与记忆
- 默认嵌入模型自托管，无 HuggingFace 依赖；离线可用内置 64 维模型
- 提供 benchmark/graph_lift/competitors 三条可复现评测命令并在 CI 门控

## 适用场景

- 让 agent 跨会话保留决策与上下文记忆
- 在长对话场景下做低 token 消耗的选择性召回
- 为 agent 记忆系统选型做同语料对比评测
- 多节点部署下维护带 read-your-writes 的记忆集群

## 场景标签

`Agent 记忆` `知识图谱` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L18: Want a server instead of a library? yantrikdb-server wraps this engine with an HTTP API, a live demo, and multi-nod
> L22: ### For AI agents (MCP — works with Claude, Cursor, Windsurf, Copilot)
> L226: - **Cognitive operations, not SQL** — `record()`, `recall()`, `relate()`, not `SELECT`

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 67 --> 84
    line [68, 72, 73, 75, 76, 77, 78, 79, 81, 82, 83, 83]
```

2026-11-06 68 → 2026-12-06 83（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `37f45c2138b9` · [字段定义](../../DATASET.md)*
