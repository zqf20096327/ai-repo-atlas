# Heek1/pulse

⭐ 3 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Heek1/pulse) · [官网](https://heek1.github.io/pulse/) · 个人维护

**面向 LLM 应用的开源可观测平台：追踪、成本、预算与隐私**

Pulse 是一个自托管的 LLM 应用可观测平台，由 Python/TypeScript SDK 与 ASP.NET Core 后端、Next.js 仪表盘组成。应用通过 SDK 或 OpenTelemetry 上报 span，Pulse 存储并展示每次模型调用的输入输出、成本、延迟与失败点。特色机制包括：SDK 端发送前遮蔽个人数据的 Privacy Shield、预算用尽后降级或拦截的 Budget Guard、基于规则的 Evals 与 LLM 评审、跨模型 Replay 与重定价模拟、SHA-256 哈希链审计日志。需 Docker 运行，支持 PostgreSQL 与 Redis Stream 架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SDK 在进程内遮蔽邮箱/电话/卡号/API key 等个人数据，仅上报计数
- Budget Guard：预算用尽时警告、切换更便宜模型或以 BudgetExceeded 拦截
- Replay 与 Model Swap Simulator：在另一模型上重放调用并对比答案与成本
- Ask Pulse：自然语言查询转化为可视化过滤器，支持 Anthropic key 服务端解析

## 适用场景

- 追踪产品中每次 LLM 调用的成本、延迟与失败原因
- 在数据离开应用前遮蔽个人敏感信息
- 为项目设置日/月预算并在超支时自动降级或拦截
- 用规则与 LLM 评审对模型回复做质量评估

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **Open-source observability for LLM applications.**
> L14: Pulse shows what the language models inside your product are doing: every model
> L16: long it took and where it failed. Your app sends it spans with a two-line

## 星数曲线

```mermaid
xychart-beta
    title "Heek1/pulse 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6e1574482685` · [字段定义](../../DATASET.md)*
