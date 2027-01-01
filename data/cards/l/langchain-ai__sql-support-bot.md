# langchain-ai/sql-support-bot

⭐ 13 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/langchain-ai/sql-support-bot) · 组织维护

**基于 LangChain 的 Chinook 示例音乐商店 SQL 支持机器人**

面向 Chinook 示例音乐商店数据库的支持型 Agent 示例：通过 LangChain 的 create_agent 提供目录搜索、销量/播放列表问答，并帮助演示客户完成购买、邮箱修改与退款请求等操作；工具仅执行有界的只读 SQLite 查询，敏感操作需用户明确批准，会话状态由 LangGraph checkpoints 保留。支持终端、Notebook 和 LangSmith Studio 三种运行方式，启动时从 GitHub 下载示例数据库。README 明确说明这是本地演示，不连接真实客户数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 LangChain create_agent 的目录搜索与销量/播放列表问答
- 只读 SQLite 查询工具，退款/邮箱修改需明确批准
- LangGraph checkpoints 保留会话与待审批状态
- 支持终端、Jupyter Notebook 与 LangSmith Studio 三种运行方式

## 适用场景

- 以自然语言查询示例音乐商店的目录与销售数据
- 学习如何用 LangChain/LangGraph 构建 SQL Agent
- 演示带人工审批的敏感操作流程

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: A LangChain support agent for the Chinook sample music store. It can search the catalog, answer questions about sale
> L32: - LangChain's `create_agent` gives the model catalog shortcuts and tools to inspect tables and run bounded, read-on
> L36: This is a local demo, not a production support service. It uses a fixed sample account, not real authentication. Do

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/sql-support-bot 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4dd1901d503f` · [字段定义](../../DATASET.md)*
