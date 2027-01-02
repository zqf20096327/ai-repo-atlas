# dropshelf/dropshelf

⭐ 220 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/dropshelf/dropshelf) · [官网](https://dropshelf.ai) · 组织维护

**自托管的 agent 产物发布与共享平台：托管 AI 生成页面**

一个自托管的货架式平台，用于存放 agent 生成的 dashboard、报告和原型等产物（drops）。发布途径包括 CLI、MCP、REST API、终端拖拽和 CI；每次发布生成版本，支持页面定点评论与修改请求、成员级共享权限、实时数据同步与文件上传，并可经管理员配置的连接器查询 Postgres、Snowflake 或调用 MCP 服务器工具。运行需 Docker 与 make，依赖 OIDC 登录、S3/GCS/Azure 存储桶与 Postgres，支持 Kubernetes 或单机部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 CLI、MCP、REST API、CI 与仪表盘拖拽等多种发布途径
- 每次发布即版本，支持定点评论与修改请求闭环
- 管理员配置连接器，drops 可查询 Postgres/Snowflake 或调用 MCP 工具，凭据留在服务器
- 提供 macOS/Linux/Windows 签名 CLI 发布与单机/Kubernetes 部署方案

## 适用场景

- 让 agent 把生成的 dashboard 发布到公司内部供同事查看与评论
- 在自有基础设施上托管 agent 产物并控制访问权限
- 同事在页面上标注修改意见，agent 读取后发布修复版本

## 场景标签

 · 领域:开发者工具/agent 基础设施

## 证据(README 行号)

> L17: Your agents make dashboards, reports and prototypes all day. dropshelf is where that work lives, on
> L41:  What dropshelf works with. Publish from AI agents over MCP, from a terminal or CI with the CLI, from scripts over 

## 星数曲线

```mermaid
xychart-beta
    title "dropshelf/dropshelf 星数(近 21 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 240
    line [20, 29, 33, 36, 41, 44, 54, 64, 144, 180, 194, 203, 207, 212, 213, 214, 215, 220, 219, 220, 220]
```

2026-12-12 20 → 2027-01-02 220（+200）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `551d532b261a` · [字段定义](../../DATASET.md)*
