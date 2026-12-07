# Tideseed/eptr2

⭐ 39 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/Tideseed/eptr2) · [官网](https://robokami.com) · 组织维护

**给土耳其电力/天然气市场数据使用者的 EPIAS 透明平台 Python 客户端**

eptr2 是访问 EPIAS 透明度平台 v2.0 API 的非官方 Python 客户端，覆盖土耳其电力与天然气市场 236 个服务：PTF/SMF 价格、消费、发电、生产计划、市场操作与失衡成本。核心机制：所有服务共用一个 call 方法，无需凭据即可发现端点（list/search/describe/schema）；提供类型化包装与复合函数、失衡/KÜPST 成本计算器；附 CLI（JSON/CSV 输出）。限制：需注册 EPIAS 平台获取凭据；MCP 等功能依赖 `[allextras]` 安装项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 call 模式访问 236 个市场数据服务，支持土耳其语别名
- 内置 MCP 服务器（18 工具）、7 个 SKILL.md 技能与机器可读 schema 的 agent 工具链
- 失衡/KÜPST 成本计算：监管参数逐时解析，单时辅助函数为免凭据纯函数
- CLI 输出 JSON/CSV 到 stdout，适配管道与无人值守使用

## 适用场景

- 获取土耳其电价、消费、发电数据用于分析
- 计算风电/光伏等机组的失衡与 KÜPST 成本
- 把 EPIAS 数据接入 Claude/Cursor 等 agent 客户端查询
- 让编码代理阅读 AGENTS.md 后自动生成 eptr2 调用代码

## 场景标签

 · 领域:能源/市场数据接入

## 证据(README 行号)

> L10: `eptr2` (**EP**IAS **Tr**ansparency **2**.0) is a Python client for the EPIAS Transparency Platform v2.0 API, cover
> L146: ## Using eptr2 with AI Agents
> L152: Gives any Model Context Protocol client (VS Code agent mode, Claude Desktop/Code, Cursor, …) **18 tools**: prices,

## 星数曲线

```mermaid
xychart-beta
    title "Tideseed/eptr2 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-26", "2026-12-07"]
    y-axis "stars" 31 --> 40
    line [32, 37, 38, 39, 39]
```

2026-11-07 32 → 2026-12-07 39（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3bdaa0a09eaf` · [字段定义](../../DATASET.md)*
