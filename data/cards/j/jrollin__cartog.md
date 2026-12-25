# jrollin/cartog

⭐ 23 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jrollin/cartog) · [官网](https://www.cartog.dev) · 个人维护

**为开发者与 AI Agent 提供预索引代码知识图的本地 CLI 与 MCP 服务器**

基于 Tree-sitter 预计算代码图（符号及其调用、导入、继承关系），提供符号搜索、调用者查询、影响分析等结构化查询，返回带签名与代码位置的命名符号而非文本块。可选 RAG 语义搜索（FTS5+向量+重排序，本地 ONNX 运行）。可作为 MCP 服务器供 16 个工具供 agent 调用，并自动写入各类编辑器/agent 配置与行为规则。单静态二进制 + SQLite，完全本地运行；97% 召回率需 PATH 上存在匹配的语言服务器。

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

- 预计算代码图：refs/impact/outline 等结构化查询，8µs–20ms 延迟
- 16 个 MCP 工具供 Claude Code、Cursor 等客户端查询，输出紧凑以控制 token 占用
- 可选本地 RAG：FTS5+向量 KNN+cross-encoder 重排序，支持 Ollama/OpenAI 兼容端点
- 支持 18 种语言，内置 LSP 自动检测提升边解析精度

## 适用场景

- 让 AI agent 用图查询替代 grep+read 以节省上下文 token
- 日常代码导航：查调用者、评估改动影响面
- 多仓库间按名称或语义查找符号
- 本地隐私环境下对代码与 Markdown 文档做语义搜索

## 场景标签

`RAG` `语义搜索` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L16: Cartog pre-computes a code graph (symbols, and the calls, imports, and inheritance between them) so you can query s
> L18: Use it from the CLI for day-to-day navigation, or as an MCP server so AI agents query the graph instead of flooding
> L120: cartog serve                     # 16 tools over stdio (+2 opt-in cross-project)

## 星数曲线

```mermaid
xychart-beta
    title "jrollin/cartog 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-09", "2026-12-25"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-26 20 → 2026-12-25 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ca8082511132` · [字段定义](../../DATASET.md)*
