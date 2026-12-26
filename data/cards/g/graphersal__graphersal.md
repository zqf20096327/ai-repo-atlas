# graphersal/graphersal

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/graphersal/graphersal) · [官网](https://graphersal.dev) · 个人维护

**Rust 内存图数据库：供应用、AI agent 与 GraphRAG 场景查询图数据**

用 Rust 编写的内存图数据库与遍历引擎，支持 ISO 标准 GQL 与 Gremlin 两种查询语言，内置向量检索用于 GraphRAG。提供浏览器 Playground、CLI（REPL 与一次性查询）、MCP server（供 Claude Code 等 MCP 客户端查询图）、带写前日志的持久化 Store，以及 Rust/Python 绑定。附带 AI 聊天面板由用户自选模型将自然语言转为查询（该项目声明此部分不适用兼容性政策）。版本 0.5 为早期发布线，经 TinkerPop Gherkin 与 openCypher TCK 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- GQL（ISO/IEC 39075）与 Gremlin 双查询语言，同一引擎运行
- 向量类型与 nearest()/similarity() 精确检索，支持 GraphRAG 一次遍历
- server 提供 MCP 端点与 AI 聊天，权限/只读/超时/内存上限控制
- 持久化 Store：写前日志、时间点回退、fork、公开文件格式规范

## 适用场景

- 为 AI agent 接入图数据查询能力（MCP）
- 构建 GraphRAG：向量检索邻近文本并沿边扩展上下文
- 在浏览器或 CLI 中交互式查询与调试图数据
- 在 Rust 或 Python 应用中嵌入图数据库

## 场景标签

`知识图谱` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L19: AI moves faster than the tools around it. We built Graphersal so you don't have to wait for them: a
> L113: - **AI agents on your graph.** The server speaks the Model Context Protocol (MCP), so Claude Code or
> L134: - **Open for integration.** Rust and Python APIs, saved (named, parameterized) queries stored in the

## 星数曲线

```mermaid
xychart-beta
    title "graphersal/graphersal 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-20", "2026-12-26"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-11-27 23 → 2026-12-26 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `814497c15970` · [字段定义](../../DATASET.md)*
