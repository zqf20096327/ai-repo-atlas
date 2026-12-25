# cuipengdba/agentsql

⭐ 30 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/cuipengdba/agentsql) · [官网](https://agentsql.cn) · 个人维护 · 中文 README

**自托管 AI 数据问答与 MCP 安全网关，带权限、脱敏与审计**

用 Go 编写的自托管产品，提供两种使用方式：自有 Web 问数工作台（提问、多轮追问、生成图表与个人 BI 大屏）以及独立 MCP Server 数据库安全网关，供外部 AI Agent 以各自身份在授权范围内查询。安全机制覆盖表、行、列权限，越权阻断，字段脱敏，临时密钥审批，签名审计归档。模型部分实测 Qwen3-4B 与 DeepSeek，数据源实测 PostgreSQL 与 MySQL。提供 Linux amd64/arm64 安装包与多架构 Docker 镜像，Linux 原生包要求 glibc ≥ 2.28 与 systemd。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自有问数工作台支持提问、多轮追问、图表与个人 BI 大屏
- 独立 MCP Server 安全网关：SQL 受控执行、脱敏与持久审计
- 表、行、列权限与越权阻断，按当前权限执行每次查询
- 签名 Linux amd64/arm64 安装包与多架构 Docker 镜像

## 适用场景

- 团队通过问答方式查询业务库并生成图表和看板
- 为外部 AI Agent 提供带权限和审计的数据库查询网关
- 企业按地区、角色限制员工可见的数据行并脱敏字段

## 场景标签

`数据分析` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: **AgentSQL（智盾）是自带精细权限控制的独立 AI 问数产品。** 在 AgentSQL 自有工作台，团队可以直接提问、多轮追问、生成图表和看板。AgentSQL 自有问数服务负责理解问题、选择受权表、编排模型和生成候选 S
> L11: AgentSQL 也可作为**独立 MCP Server 数据库安全网关**部署。员工问数和外部 AI 客户端各用自己的身份与授权，共用受控执行、结果脱敏和持久审计。
> L82: |**模型与数据源**|实测 Qwen3-4B 与 DeepSeek Flash 推理与恢复、PostgreSQL 路径及 MySQL 8.4.13 InnoDB 单表问数、列授权登记与凭据轮换，另支持可选的同库双基表等值内连接。

## 星数曲线

```mermaid
xychart-beta
    title "cuipengdba/agentsql 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-23", "2026-12-25"]
    y-axis "stars" 22 --> 31
    line [23, 24, 26, 27, 29, 30, 30]
```

2026-11-26 23 → 2026-12-25 30（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c73dd2e2332a` · [字段定义](../../DATASET.md)*
