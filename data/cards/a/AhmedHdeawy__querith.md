# AhmedHdeawy/querith

⭐ 3 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/AhmedHdeawy/querith) · 个人维护

**让 AI 代理安全直连 MySQL/PostgreSQL/MongoDB 的 MCP 服务器**

一个 MCP 服务器，让 AI 代理（如 Claude Code、Cursor）直接查询 MySQL、PostgreSQL 与 MongoDB，含 SSH 堡垒机背后的数据库。默认只读，写操作需逐连接、逐调用显式开启并在客户端确认。安全机制分多层：只读事务、SQL 词法分析、表/列访问策略、个人数据脱敏、防篡改审计日志、行数与超时限制。通过 npm 分发，单个 JSON 配置文件管理多数据库连接，密钥可来自环境变量、文件或 macOS 钥匙串。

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

- 内置 SSH 隧道，支持堡垒机与私有网络中的 mongodb+srv 集群
- 默认只读，写操作需连接级、调用级与客户端确认三重开启
- SQL 策略基于完整语法树解析而非模式匹配，解析失败即拒绝
- 防篡改审计日志，每行含前一行哈希，可用 querith audit verify 校验

## 适用场景

- 让 AI 代理直接回答关于生产数据库的自然语言问题
- 通过堡垒机访问私有网络中的数据库而无需手工搬运查询
- 限制 AI 只能读取指定表列并自动脱敏个人数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: Let your AI agent query **MySQL, PostgreSQL and MongoDB** directly, including databases behind SSH bastions, withou
> L29: claude mcp add querith -s user -- npx -y querith

## 星数曲线

```mermaid
xychart-beta
    title "AhmedHdeawy/querith 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b760fb358fe5` · [字段定义](../../DATASET.md)*
