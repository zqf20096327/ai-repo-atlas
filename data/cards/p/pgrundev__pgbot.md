# pgrundev/pgbot

⭐ 1,568 · Go · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/pgrundev/pgbot) · [官网](https://pgbot.dev) · 个人维护

**面向开发者的只读 PostgreSQL 健康诊断静态二进制**

单个静态二进制以 pg_monitor 只读角色连接 PostgreSQL，读取其自身统计视图，在 Go 中确定性地计算各项发现，输出按严重程度分级的健康报告，并通过本地基线记录两次运行之间的变化。核心诊断无需 AI 密钥；可选的 ask/explain 层在相同发现之上生成自然语言解释。支持 --json 版本化契约、MCP 服务器、技能与 Claude Code 插件，供 agent 与脚本消费结构化发现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 只读路径：pg_monitor 角色加会话级只读锁定，任何写权限均不使用
- 确定性发现由 Go 从 SQL 计算，AI 仅解释不生成
- 本地基线记录变化并解释其意义
- 版本化 --json 契约（当前 1.8.0）与 MCP 服务器面向 agent

## 适用场景

- 不部署监控平台的前提下快速诊断 PostgreSQL 数据库健康状态
- 排查不属于自己的数据库时获取只读诊断报告
- 让 AI agent 通过 --json 或 MCP 读取结构化 Postgres 发现

## 场景标签

 · 领域:数据库工具/可观测性

## 证据(README 行号)

> L58: - **Deterministic** — every finding is computed in Go from SQL; AI only explains.
> L144: `pgbot explain` put a plain-language AI reading on top of the same findings.
> L160: |**Findings are deterministic**|Every finding is computed in Go from SQL. The optional AI layer explains findings;

## 星数曲线

```mermaid
xychart-beta
    title "pgrundev/pgbot 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1522 --> 1574
    line [1526, 1528, 1532, 1536, 1540, 1550, 1556, 1560, 1561, 1563, 1564, 1565, 1566, 1568, 1566, 1570, 1569, 1568, 1568]
```

2026-12-04 1,526 → 2027-01-02 1,568（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e9f655e44e77` · [字段定义](../../DATASET.md)*
