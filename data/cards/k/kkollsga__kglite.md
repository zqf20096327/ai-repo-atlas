# kkollsga/kglite

⭐ 82 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/kkollsga/kglite) · 个人维护

**面向 LLM agent 的嵌入式 Cypher 知识图谱库**

KGLite 是 Python/Rust 双语言的嵌入式图数据库引擎，进程内运行、无外部数据库服务，wheel 无必需 Python 依赖。核心机制包括：describe() 四级渐进式 schema 摘要适配 LLM 上下文窗口、FOR VALID_TIME AS OF 历史时点查询、声明式本体对构建与写入的校验门控。附带捆绑的 MCP 服务器、CLI REPL、Bolt 服务器（兼容 Neo4j 驱动）及 Java/C ABI/Node.js 绑定；图数据可被 MCP 客户端以工具+技能形式查询。支持向量/BM25 混合检索与多智能体共享图契约，MIT OR Apache-2.0 双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- describe() 四级渐进式 schema，按类型数量切换摘要层级
- 捆绑 MCP 服务器，一条命令将 .kgl 图暴露为 agent 工具
- FOR VALID_TIME AS OF 对全部节点与关系做历史时点查询
- text_score() 向量 + BM25 + score_fuse() 单查询混合检索

## 适用场景

- 把法律判例、Wikidata 切片或 SQL 仓库变成 agent 可推理的图
- 文档/实体/边同图存储的 RAG 结构化检索
- 解析代码库为函数/类图做结构 diff 与代码审查
- 将 Markdown/Obsidian 知识库或 Claude 记忆目录导入为可查询的 agent 记忆

## 场景标签

`知识图谱` `Agent 记忆` `RAG` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L1: # KGLite: a knowledge graph for Python, built for LLM agents
> L31: Then hand the same file to an agent. The MCP server is bundled in the wheel:
> L250: |**MCP server**: serve a graph to AI agents as tools + skills|bundled with the wheel: `kglite-mcp-server --graph <

## 星数曲线

```mermaid
xychart-beta
    title "kkollsga/kglite 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-12-05", "2026-12-17"]
    y-axis "stars" 78 --> 83
    line [79, 80, 81, 82, 82]
```

2026-11-18 79 → 2026-12-17 82（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `982c24593753` · [字段定义](../../DATASET.md)*
