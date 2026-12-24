# cuipengdba/agentsql

⭐ 30 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/cuipengdba/agentsql) · [官网](https://agentsql.cn) · 组织维护 · 中文 README

**企业自托管 AI 问数产品：带权限、脱敏与审计的 SQL 问答**

Go 编写的自托管 AI 问数产品（AgentSQL/智盾），提供两种使用形态：自有工作台让团队提问、多轮追问、生成图表与个人 BI 大屏；以及独立 MCP Server 安全网关，为外部 AI 客户端提供受控 SQL 执行、越权阻断、字段脱敏与持久审计。权限模型覆盖表、行、列三级及临时密钥、双人审批、离职撤权。实测数据库为 PostgreSQL 与 MySQL 8.4 InnoDB 单表场景，模型侧记录 Qwen3-4B 与 DeepSeek 的推理与恢复验证。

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

- 表、行、列三级权限与按策略脱敏，每次查询按当前权限执行
- 可作独立 MCP Server 安全网关，外部 Agent 与员工问数分身份共用审计
- 审计归档连续接收与可验签的审计证据导出
- 签名 Linux amd64/arm64 安装包与多架构 Docker 镜像，支持断网 systemd 安装与回滚

## 适用场景

- 销售/经理按人看到不同订单范围的数据库问数
- 给外部 AI Agent 配 API Key，在授权范围内安全查询业务库
- 上传 Excel/CSV 做个人文件问数并生成图表与仪表板
- 按工作空间导出审计证据供外部归档对账

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **AgentSQL（智盾）是自带精细权限控制的独立 AI 问数产品。** 在 AgentSQL 自有工作台，团队可以直接提问、多轮追问、生成图表和看板。AgentSQL 自有问数服务负责理解问题、选择受权表、编排模型和生成候选 S
> L58: |**独立 MCP 安全网关**|给外部 AI Agent 配置 Agent API Key，让 MCP 工具在授权范围内查询|MCP Server 操作|

## 星数曲线

```mermaid
xychart-beta
    title "cuipengdba/agentsql 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 22 --> 31
    line [23, 24, 26, 27, 29, 30, 30]
```

2026-11-25 23 → 2026-12-24 30（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `daa54bbf972a` · [字段定义](../../DATASET.md)*
