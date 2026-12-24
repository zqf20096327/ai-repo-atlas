# jrollin/cartog

⭐ 23 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jrollin/cartog) · [官网](https://www.cartog.dev) · 个人维护

**给开发者与 AI agent 的本地代码知识图谱索引与查询工具**

基于 tree-sitter 预构建代码符号图（调用、导入、继承边），以 CLI 提供符号查找、引用追踪与影响分析等结构化查询；可选 RAG 语义检索采用 FTS5+向量 KNN+交叉编码器重排序三级混合管线，模型经 ONNX Runtime 本地运行。亦可作为 MCP server（16 个工具）供 agent 调用，输出按 token 预算压缩。单个静态二进制+SQLite，100% 本地运行；97% 召回率依赖 PATH 上的语言服务器，否则降至约 25-37%。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预计算符号图支持 who-calls/impact 等结构化查询，8 µs–20 ms 延迟
- 可选本地 RAG：FTS5+向量 KNN+交叉编码器重排序，无需 API key
- MCP server 16 个工具，兼容主流编辑器与 agent 客户端
- 自动检测 PATH 上的 16 种语言服务器提升边解析率

## 适用场景

- 在大型代码库中查找符号引用与变更影响链
- 让 Claude Code/Cursor 等 agent 以低 token 成本查询代码结构
- 离线环境下对私有代码库做语义检索

## 场景标签

`知识图谱` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L16: Cartog pre-computes a code graph (symbols, and the calls, imports, and inheritance between them) so you can query s
> L18: Use it from the CLI for day-to-day navigation, or as an MCP server so AI agents query the graph instead of flooding
> L106: Three-tier hybrid pipeline: **FTS5 keyword** + **vector KNN** + **cross-encoder re-ranking**. Indexes both code (f

## 星数曲线

```mermaid
xychart-beta
    title "jrollin/cartog 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-29", "2026-12-09", "2026-12-24"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-25 20 → 2026-12-24 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5becebd0fbe2` · [字段定义](../../DATASET.md)*
