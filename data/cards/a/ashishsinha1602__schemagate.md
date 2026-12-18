# ashishsinha1602/schemagate

⭐ 131 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/ashishsinha1602/schemagate) · [官网](https://ashishsinha1602.github.io/schemagate/) · 个人维护

**Text-to-SQL 的按权限裁剪 schema 的选择器库**

一个 Python 库与 CLI：在文本转 SQL 之前按调用者授权过滤数据库目录，只把允许读取且问题相关的表送入提示词，避免 RLS 静默过滤导致的"无记录"误答。选择器本身不调用模型（BM25 + 离线哈希嵌入，毫秒级），可选开启自有模型辅助增选表。支持 Postgres、Oracle、MySQL、SQL Server、SQLite，与 LangChain、LlamaIndex、MCP 等集成。唯一依赖 SQLAlchemy，无 API key 也能用；另有商业托管版 schemagate.app。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按调用者授权预过滤，受限表不进入提示词
- 选择器离线运行（BM25+哈希嵌入），默认无需 API key 与模型调用
- 集成 LangChain、LlamaIndex、MCP、Pydantic AI，可选模型辅助增选
- 提供 schemagate studio 本地页面与浏览器版演示

## 适用场景

- 给 SQL Agent 限制模型可见的表并节省 token
- 让团队按各自权限用自然语言查询数据库
- 排查 RLS 导致的"查无数据"类误答

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L20: Most text-to-SQL prompts carry the whole schema, and on a big database that is most of the prompt, on every questio
> L214: tables everywhere: Python, the CLI, MCP, Studio, LangChain, LangGraph, LlamaIndex and Pydantic AI. OpenAI, Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "ashishsinha1602/schemagate 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 126 --> 141
    line [137, 128, 127, 128, 129, 140, 139, 140, 131, 131]
```

2026-11-19 137 → 2026-12-18 131（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `effce34332e4` · [字段定义](../../DATASET.md)*
