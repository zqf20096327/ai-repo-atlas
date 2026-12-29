# tenatarika/vex

⭐ 14 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tenatarika/vex) · 个人维护

**为 AI agent 提供快速混合代码搜索的 Rust CLI/MCP 工具**

单二进制代码搜索工具：索引时构建 FST + BM25 + 调用图 + 类型层级 + 三跳索引，查询时以三通道混合（结构 FST 名称、BM25 稀有词、语义 HNSW 嵌入）经 RRF 融合返回排序结果，符号查询约 4-5ms。支持 20 种语言（tree-sitter），8 种语言提供 binder 级严格引用解析，提供 vex callers/callees/show/usages 等命令。通过 vex-mcp 提供 MCP 服务器接入 agent 工作流，输出紧凑以节省 token。作者明确列出局限：非 LSP 替代、无动态派发可见性、Python 框架模式覆盖有缺口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FST+BM25+HNSW 三通道混合搜索，RRF 融合，预建索引后约 4-5ms 查询
- tree-sitter 索引 20 种语言，8 种支持 --strict binder 级引用解析
- vex-mcp MCP 服务器接入 agent 工作流，紧凑输出平均省约 6x token
- 单二进制零配置，无需 LSP 服务器、数据库或 Docker

## 适用场景

- 在 Claude Code 等 agent 会话中做快速符号搜索与调用图查询
- 不记得确切符号名时按语义找代码，同时避免纯语义搜索的噪声
- 从压缩后的 JS/CSS 中提取符号体以节省上下文 token

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L21: **Pick the right tool**: `vex check` for "does `Foo` exist?", `vex search` for "find me something about retries". `
> L63: **Best for**: fast symbol search in AI agent workflows where token efficiency matters. Not a replacement for LSP-ba
> L83: - `vex-search-mcp` only installs the MCP server. It runs the `vex` CLI, so install `vex-search` too and keep `vex` 

## 星数曲线

```mermaid
xychart-beta
    title "tenatarika/vex 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-23", "2026-12-29"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-11-30 12 → 2026-12-29 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `552a110a179d` · [字段定义](../../DATASET.md)*
