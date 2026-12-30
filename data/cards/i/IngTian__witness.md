# IngTian/witness

⭐ 13 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/IngTian/witness) · [官网](https://github.com/IngTian/witness#readme) · 个人维护

**把 AI 会话流蒸馏为带日期变更历史的 MCP 记忆服务**

纯 Go 单二进制工具，将文本流（AI 编码会话、市场评论、研究笔记等）处理为带日期的变更记录：原始记录→观察→带日期属性 facet→叙事四阶段蒸馏。属性值变更时保留旧值与来源，形成双时态历史而非覆盖。本地 SQLite 加 markdown 存储，本地多语（英/中）嵌入，通过 MCP 供 agent 查询（get_profile/get_facets/search_observations）。默认 lens 面向个人，非人物语料需自写 lens；需要数周素材才有可看输出。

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

- 双时态属性历史：变更时关闭旧值并记录驱动来源
- 纯 Go 单二进制，无 Python/外部服务/向量数据库
- 本地 SQLite+markdown 存储，本地嵌入，无遥测
- MCP 服务接口，agent 可按需读取 profile/facets

## 适用场景

- 跨 AI 编码会话保留学到的经验与思维变化
- 让 coding agent 查询我的工作习惯记忆而无需重复解释
- 把市场新闻或研究笔记蒸馏为带出处的变更史

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: witness MCP server
> L14: archive plus plain markdown, served to your agent over MCP.
> L170: Your agent reads the same archive over MCP — `get_profile`, `get_facets`, `search_observations`.

## 星数曲线

```mermaid
xychart-beta
    title "IngTian/witness 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-30"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-30 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `52ff2f44fadd` · [字段定义](../../DATASET.md)*
