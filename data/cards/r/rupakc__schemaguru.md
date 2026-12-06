# rupakc/schemaguru

⭐ 3 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/rupakc/schemaguru) · [官网](https://rupakc.github.io/schemaguru/) · 个人维护

**为数据仓库上的 AI agent 提供自动化 schema 知识测量与上下文服务**

SchemaGuru 爬取数据仓库目录，测量真实成立的 join、值分布、枚举、空值率等事实，拒绝会成倍放大行数的 join 路径，并允许人通过 YAML 修正其输出。它以问题范围限定、token 预算约束的形式向 agent 交付知识：prompt 文本、JSON 工具调用、MCP 服务器或框架适配器。以 pip 包形式安装，仓库驱动、LLM provider 与 agent 框架均为可选 extra；提供 CLI，永不写入仓库，LLM 默认对个人数据脱敏。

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

- 测量式 schema 知识：join 匹配、fan-out、唯一性、空值率、观测枚举值，每条数字带方法与日期标注
- 问题范围限定、token 预算约束的上下文视图，字节确定性并带指纹用于 CI 漂移检查
- 多种交付面：JSON 工具与 dispatcher、stdio/HTTP MCP 服务器、LangChain/LlamaIndex/OpenAI Agents/Anthropic 适配器
- 隐私默认脱敏（emails/phones/cards 等替换为形状标记），raw 需显式 opt-in

## 适用场景

- 让写 SQL 的 agent 拿到经过测量验证的 join 路径与枚举事实
- 从 dbt manifest 导入表与列级血缘供 agent 查询
- 在 CI 中通过 diff 与退出码跟踪 schema 知识的漂移

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Schema intelligence for AI agents on data warehouses.** SchemaGuru crawls a warehouse's
> L105: |**Agent surface**|JSON tool specs and a dispatcher; an MCP server over stdio and streamable HTTP; LangChain, Llam

## 星数曲线

```mermaid
xychart-beta
    title "rupakc/schemaguru 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `4b3df1b1e5d7` · [字段定义](../../DATASET.md)*
