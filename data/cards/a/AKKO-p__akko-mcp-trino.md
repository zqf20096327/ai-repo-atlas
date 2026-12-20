# AKKO-p/akko-mcp-trino

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/AKKO-p/akko-mcp-trino) · [官网](https://akko-ai.com) · 组织维护

**给 AI agent 提供只读、按用户身份受控访问 Trino 的 MCP 服务器**

面向 Trino 湖仓的 MCP 服务器，提供九个工具：查找表与列、描述 schema、列出 catalog、解释或执行查询。服务器在 SQL AST 层拒绝一切写操作，默认 jwt 模式下通过 OAuth 2.0 Token Exchange 将每个查询以发起用户身份交给 Trino，由 Trino 既有访问控制（OPA/Ranger/内置规则）决定可见数据；结果受行数、字节数与时间预算限制，每次调用留下审计行。支持任意 MCP host，服务器本身不与任何模型通信。以 Python 包、容器与 Helm chart 形式分发。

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

- SQL 解析为 AST，含 CTE/子查询/表函数在内的写操作在到达 Trino 前被拒绝
- 四种身份模式：jwt（默认，RFC 8693 token 交换）、impersonation、service 等
- 行数上限（100，带 truncated 标志）、查询 60 秒/工具调用 120 秒时间预算
- 每次调用与拒绝输出一条以 X-Request-Id 键控的审计行，无遥测外发

## 适用场景

- 让 AI agent 以每个用户自己的数据权限只读查询企业湖仓
- 通过 OPA/Ranger 既有策略控制 agent 可见数据，无需复制规则
- 需要按调用留审计痕迹的数据访问场景

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L24: akko-mcp-trino is an MCP server for Trino. An agent can use it
> L114: - **Any MCP host, any model.** Cursor, Claude Desktop, VS Code and the Python SDK; and any model, Mistral included
> L156: |Models|any: the server never talks to a model|

## 星数曲线

```mermaid
xychart-beta
    title "AKKO-p/akko-mcp-trino 星数(近 6 点)"
    x-axis ["2026-10-19", "2026-11-08", "2026-11-10", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 3 --> 12
    line [4, 6, 7, 10, 11, 11]
```

2026-10-19 4 → 2026-12-20 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d68a6f2a601d` · [字段定义](../../DATASET.md)*
