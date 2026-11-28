# sanonone/kektordb

⭐ 90 · Go · NOASSERTION · 推送 2026-11-09 · [GitHub](https://github.com/sanonone/kektordb) · 个人维护

**给 AI agent 提供持久记忆的向量+时序知识图谱引擎**

以 Go 编写的 AI 记忆系统：HNSW 向量检索与时序知识图谱结合，内置认知引擎持续分析数据、检测矛盾、追踪重要性并让未访问的记忆按可配置模型（指数/线性/阶跃/Ebbinghaus）衰减。以 MCP 服务器、独立 REST 服务器、嵌入式 Go 库或 AI Gateway 四种模式运行，提供 49 个 agent 工具及 Python/TypeScript/Go 客户端。定位单节点嵌入场景，不支持集群。许可证 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HNSW 向量检索 + 时序知识图谱 + BM25 关键词的混合搜索
- Gardener 后台进程：去重、矛盾检测（LLM 分析）、知识缺口识别
- 记忆随时间衰减/强化，支持版本演化历史（semantic git）
- 内置 ONNX embedder（all-MiniLM-L6-v2，384 维）实现本地零配置嵌入

## 适用场景

- 为 AI agent 跨会话保存与召回记忆
- 用 MCP 接入 Claude、Cursor 等客户端的 agent 记忆
- 零代码方式在 Chat UI 与 LLM 之间做 RAG
- 对知识做时间回溯查询与演化追踪

## 场景标签

`Agent 记忆` `知识图谱` `向量数据库` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L19: KektorDB is an **AI memory system** - not a database that stores data, but an engine that **understands** what it s
> L69: **Run It Your Way.** Standalone REST server, embedded Go library (zero network overhead), MCP server for AI agents,
> L194: **Single-node:** KektorDB does not support clustering. It scales vertically within the limits of a single machine.

## 星数曲线

```mermaid
xychart-beta
    title "sanonone/kektordb 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-20", "2026-11-28"]
    y-axis "stars" 87 --> 92
    line [88, 89, 90, 91, 90, 90]
```

2026-10-26 88 → 2026-11-28 90（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `6b30a2d93d32` · [字段定义](../../DATASET.md)*
