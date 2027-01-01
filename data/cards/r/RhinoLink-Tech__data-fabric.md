# RhinoLink-Tech/data-fabric

⭐ 58 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/RhinoLink-Tech/data-fabric) · [官网](https://datafabric.semovix.com) · 组织维护 · 中文 README

**给 AI Agent 的自托管只读数据网关，按权限查询数据库**

可自托管的只读数据网关：多个 Agent 通过 MCP 或 REST 查询同一数据源，各自只能读取获准的数据，数据库密码保留在网关侧。执行时校验调用者身份、数据源授权与只读 SQL，支持表/行/列级访问限制，撤权后旧游标无法继续翻页，并通过审计事件追溯每次访问的准拒原因。跨源关联可接入 Trino 等联邦引擎；已在 PostgreSQL 与 MySQL 上验证，提供本地 SQLite 演示与 docker compose 部署方式。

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

- Agent 经 MCP 或 REST 查询同一数据源，无需持有数据库密码
- 表/行/列级访问限制，撤权后旧游标停止翻页
- 审计事件记录谁查询了哪个数据源及准拒原因
- 行列权限预览与本地租户隔离演示脚本

## 适用场景

- 让客服助手只读取已发货订单号，禁止查询金额字段
- 多个 Agent 共享同一数据源但权限各自独立
- 审计 AI 应用的数据库访问记录与拒绝原因
- 本地验证多租户数据隔离逻辑

## 场景标签

 · 领域:数据基础设施/Agent 数据访问

## 证据(README 行号)

> L7: Data Fabric 是可自托管的只读数据网关。多个 Agent 可通过 **MCP 或 REST** 查询同一数据源，各自只能读取获准的数据，无需持有数据库密码。
> L59:  Agent 或应用经 MCP 或 REST 发起查询。Data Fabric 校验身份和权限，向数据源提交获准的只读 SQL，再把允许读取的结果返回给调用者。
> L17: **连接其他 AI 助手**　将 Codex、Claude Code 或其他 MCP 客户端连接到你的 Data Fabric 服务。授权后，先让助手列出可用的数据源，再查看一张表的字段。

## 星数曲线

```mermaid
xychart-beta
    title "RhinoLink-Tech/data-fabric 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 55 --> 59
    line [56, 58]
```

2026-12-31 56 → 2027-01-01 58（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `62540e2a541b` · [字段定义](../../DATASET.md)*
