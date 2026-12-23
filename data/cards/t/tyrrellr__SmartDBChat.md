# tyrrellr/SmartDBChat

⭐ 11 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/tyrrellr/SmartDBChat) · 个人维护 · 中文 README

**自然语言查询数据库的工作台：NL2SQL+可视化**

FastAPI + React 前后端分离的数据库问答工作台：用户用自然语言提问，系统构建表-列-外键 SchemaGraph 发现 JOIN 路径，生成经 sqlglot AST 校验的只读 SQL，带 Preflight 预检、有界纠错重试与多数投票高精度模式，输出流式解读与 Recharts 图表。内置 MCP Server（STDIO/SSE/Streamable HTTP）可对接外部 AI 客户端，支持注册登录、RBAC（首用户为 admin）与服务端 SQLite 持久化。运行需 Python 3.10+、uv、Node.js 20+，数据库可用 MySQL 或内置 SQLite 沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图谱 Schema Linking 自动发现跨表最短 JOIN 路径
- sqlglot AST 拦截写操作、注入与高危函数，只读护栏
- 内置 MCP Server 暴露 6 大工具，一键生成 Cursor/Claude Desktop 配置
- 多策略候选 SQL + 执行签名多数投票的高精度模式

## 适用场景

- 业务人员不写 SQL 直接用中文查数据库并出图
- 把数据库查询能力通过 MCP 接入 Cursor 等 AI 客户端
- 用黄金用例离线评测 NL2SQL 准确率与安全拦截率

## 场景标签

`数据分析` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L3: SmartDBChat 是一个基于大语言模型（LLM）的自然语言数据库查询与分析工作台（NL2SQL + BI + MCP）。用户无需编写 SQL，只需用自然语言提问，系统即可自动完成图谱 Schema Linking、生成受 AS
> L20: 系统基于 OpenAI 兼容协议，侧边栏/连接弹窗内置主流服务商预设（也支持任意自定义端点）：

## 星数曲线

```mermaid
xychart-beta
    title "tyrrellr/SmartDBChat 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-23"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-20 11 → 2026-12-23 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `abfaacc4f631` · [字段定义](../../DATASET.md)*
