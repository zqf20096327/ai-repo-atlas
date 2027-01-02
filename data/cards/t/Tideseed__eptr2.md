# Tideseed/eptr2

⭐ 40 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Tideseed/eptr2) · [官网](https://robokami.com) · 组织维护

**土耳其电力和天然气市场数据的 Python API 客户端**

eptr2 是 EPIAS 透明度平台 v2 API 的非官方 Python 客户端，覆盖土耳其电力与天然气市场 236 个数据服务：价格（PTF/SMF）、消费、发电、生产计划、市场操作与不平衡成本计算。提供统一的 call 方法、带类型提示的包装函数、组合查询函数与 CLI；凭据经 .env 存储，支持票据缓存、实验性本地 SQLite 归档。附带 MCP server（20 个工具）、8 个 agent 技能与 AGENTS.md，可接入 Claude Code、Cursor 等客户端。需注册 EPIAS 平台获取凭据；2027-01-01 起部分数据可能停止发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 call 模式访问 236 个 EPIAS 数据服务，支持土耳其语别名
- 内置不平衡/KÜPST 成本计算函数，纯函数部分无需凭据
- 提供 MCP server（20 个工具）与 8 个 SKILL.md 技能供 agent 使用
- CLI 输出 JSON/CSV 到 stdout，可管道衔接

## 适用场景

- 获取土耳其电力市场价格、消费与发电数据
- 计算 2026 规则下的不平衡价格与 KÜPST 成本
- 通过 MCP 在 Claude/Cursor 中用自然语言查询市场数据
- 无人值守生产环境中批量拉取并本地归档数据

## 场景标签

 · 领域:能源/数据接入

## 证据(README 行号)

> L19: `eptr2` (**EP**IAS **Tr**ansparency **2**.0) is a Python client for the EPIAS Transparency Platform v2.0 API, cover
> L163: ## Using eptr2 with AI Agents
> L169: Gives any Model Context Protocol client (VS Code agent mode, Claude Desktop/Code, Cursor, …) **20 tools**: prices,

## 星数曲线

```mermaid
xychart-beta
    title "Tideseed/eptr2 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-12-04 39 → 2027-01-02 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5af72388dbf2` · [字段定义](../../DATASET.md)*
