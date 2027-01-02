# isdaniel/pgtuner_mcp

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/isdaniel/pgtuner_mcp) · 个人维护

**给 AI 客户端用的 PostgreSQL 性能调优 MCP 服务器**

一个 Model Context Protocol 服务器，向 Claude Desktop 等 MCP 客户端暴露 PostgreSQL 调优工具：从 pg_stat_statements 提取慢查询、EXPLAIN 分析执行计划、基于工作负载给出索引建议，并借助 HypoPG 做假设索引测试。另含数据库健康评分、VACUUM 监控、I/O 与配置分析。支持 stdio、SSE 与 Streamable HTTP 三种传输模式，内置只读事务、语句超时、Bearer token 与 DNS-rebinding 防护等安全机制，通过 pip 或源码安装。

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

- 慢查询提取、执行计划分析与 AI 索引推荐
- HypoPG 假设索引测试（不占用磁盘）
- 健康评分、VACUUM 监控、I/O 与配置分析工具集
- stdio/SSE/Streamable HTTP 三种服务器模式与安全加固（只读事务、token 认证、CORS/Host 校验）

## 适用场景

- 在 Claude Desktop 中对话式排查 PostgreSQL 慢查询
- 上线前用假设索引验证索引方案收益
- 持续监控数据库健康、锁竞争与 autovacuum 状态
- 通过 HTTP 模式在团队内共享调优服务

## 场景标签

 · 领域:数据库/运维工具

## 证据(README 行号)

> L13: A Model Context Protocol (MCP) server that provides AI-powered PostgreSQL performance tuning capabilities. This ser
> L66: ### Standard Installation (for MCP clients like Claude Desktop)

## 星数曲线

```mermaid
xychart-beta
    title "isdaniel/pgtuner_mcp 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-20", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-04 31 → 2027-01-02 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `a6e8a930d92c` · [字段定义](../../DATASET.md)*
