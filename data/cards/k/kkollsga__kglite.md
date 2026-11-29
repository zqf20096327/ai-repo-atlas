# kkollsga/kglite

⭐ 81 · Rust · MIT · 推送 2026-11-27 · [GitHub](https://github.com/kkollsga/kglite) · 个人维护

**给 LLM agent 用的嵌入式 Cypher 知识图谱库**

以 Python/Rust 为主的嵌入式图数据库，图引擎进程内运行，无需外部数据库服务，Python wheel 无必需运行时依赖。核心面向 LLM agent 场景：内嵌 MCP server 一条命令把图暴露为工具，describe() 输出适配上下文窗口的渐进式 schema，支持向量与 BM25 混合检索、有效时间查询、本体写入校验。另提供 Java/C ABI/CLI/Node.js/Bolt server 七种接入方式，代码图谱构建由独立项目 codingest 承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server 内嵌于 wheel，一条命令把 .kgl 图暴露给 MCP 客户端
- describe() 提供四档渐进式 schema，适配 LLM 上下文窗口
- text_score() 向量相似与 BM25/ score_fuse() 在单条 Cypher 查询内混合检索
- 本体声明（define_ontology）在构建与每次写入时做 warn/error 级校验

## 适用场景

- 把法律判例、监管规则等领域资料建成 agent 可查询的图谱
- 在文档/实体/关系同一张图上做结构化 RAG 检索
- 解析代码库为函数/类图供 agent 做代码审查
- 多个 agent 通过共享 .kgl 文件协作并按角色限制写权限

## 场景标签

`Agent 记忆` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L10: KGLite is an embedded, Cypher-queryable knowledge graph for Python and Rust.
> L31: Then hand the same file to an agent. The MCP server is bundled in the wheel:
> L106: ## Serve it to an agent

## 星数曲线

```mermaid
xychart-beta
    title "kkollsga/kglite 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-29"]
    y-axis "stars" 72 --> 82
    line [74, 73, 76, 77, 78, 79, 80, 81, 81]
```

2026-10-27 74 → 2026-11-29 81（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ca652c0b2e33` · [字段定义](../../DATASET.md)*
