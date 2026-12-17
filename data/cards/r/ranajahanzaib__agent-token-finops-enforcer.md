# ranajahanzaib/agent-token-finops-enforcer

⭐ 3 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ranajahanzaib/agent-token-finops-enforcer) · 个人维护

**AI 应用的运行时成本归因与预算控制网关及分析面板**

TokenGuard 是一个早期阶段的开源项目，由三部分组成：Go 网关提供 OpenAI 兼容的本地 mock 端点与基于 PostgreSQL 的项目预算准入检查；FastAPI/DuckDB 分析服务接受 OTLP/HTTP JSON 与 protobuf 追踪，做 GenAI 归一化、span 去重与用量汇总；React 面板展示功能经济学、agent 运行与用量明细。完全离线运行，无需任何付费服务商凭证；数据为合成模拟，费用为估算而非账单。策略、执行日志等区块在本版本中未连接持久化数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Go 网关提供 OpenAI 兼容 mock 端点与 PostgreSQL 预算准入（幂等键去重、余额序列化）
- FastAPI/DuckDB 分析服务接受 OTLP JSON/protobuf 追踪，含 GenAI 属性归一化与 span 去重
- React 面板展示功能经济学、agent 运行、用量浏览等持久化视图
- Docker Compose 一键启动本地演示栈，端口绑定 127.0.0.1

## 适用场景

- 本地演示 AI 应用的按项目/功能维度的成本归因
- 为 GenAI 追踪数据接入 OTLP 采集与用量分析管道
- 验证项目预算准入与预留账本的实现思路

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: TokenGuard is an early-stage open-source project exploring cost attribution and runtime spending controls for AI app
> L27: The local gateway provides a deterministic mock endpoint and a PostgreSQL-backed project budget check. Analytics ac

## 星数曲线

```mermaid
xychart-beta
    title "ranajahanzaib/agent-token-finops-enforcer 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `42f029130e51` · [字段定义](../../DATASET.md)*
