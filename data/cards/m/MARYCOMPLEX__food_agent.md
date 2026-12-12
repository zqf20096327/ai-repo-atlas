# MARYCOMPLEX/food_agent

⭐ 11 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/MARYCOMPLEX/food_agent) · 个人维护 · 中文 README

**面向餐饮决策的评论取证与商户核验调研 Agent 平台**

将社交评论挖掘与商户结构化档案拆解为标准 MCP 服务，通过自适应多轮调研工作流完成候选发现、广告过滤、跨平台对齐与争议归档。前端为 React 对话工作台与 /ops 运维后台，后端 FastAPI + Temporal 编排持久化任务，PostgreSQL/pgvector 与 Redis 维护用户偏好等长期记忆。主仓库不内置爬虫签名器或明文凭据，外部站点会话需通过扫码、受控浏览器验证或 Cookie 导入激活。以源码方式安装运行，需自备 Python 3.12、Node.js 20+、PostgreSQL、Redis 与 Temporal。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 评论优先取证：深入小红书评论与嵌套回复提取真实提名与避雷线索
- 多轮调研工作流：候选发现、广告过滤、跨平台对齐与争议归档
- pgvector + Redis 维护长期记忆，证据不足时自动增量补采
- /ops 后台实时监控 MCP 连接健康度、工具注册量与任务吞吐

## 适用场景

- 按城市/区县发现真实食客提名的餐厅并过滤营销软文
- 对比多家门店的招牌菜、评分与人均消费
- 运维视角监控 MCP 通道与调研任务执行情况

## 场景标签

`Agent 记忆` `网页抓取` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Food Agent** 是一个面向真实餐饮决策的多源取证与核验系统。平台将社交评论挖掘与商户结构化档案解耦为标准 **MCP (Model Context Protocol)** 服务，通过自适应多轮调研工作流完成候选发现、
> L74: - Python `3.12`（推荐使用 `uv`）
> L76: - PostgreSQL `15+`（安装 `pgvector` 扩展）、Redis `7+`、Temporal CLI (`temporal server start-dev`)

## 星数曲线

```mermaid
xychart-beta
    title "MARYCOMPLEX/food_agent 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12"]
    y-axis "stars" 10 --> 13
    line [12, 11, 11]
```

2026-12-02 12 → 2026-12-12 11（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9a7507891142` · [字段定义](../../DATASET.md)*
