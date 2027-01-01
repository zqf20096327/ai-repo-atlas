# HarnessRouter/harnessrouter

⭐ 4,871 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/HarnessRouter/harnessrouter) · [官网](https://harnessrouter.ai/) · 组织维护

**把多个 agent harness 统一为一个自托管 API 的基础设施层**

面向在产品中集成编码 agent 的团队：将 Codex、Claude Code、Hermes 等 37 种 harness 作为可插拔后端，通过实现 Unified Harness Protocol（UHP）与 OpenAI Responses 兼容 API 提供任务执行、会话持久化、流式进度、文件收发、取消与结构化失败处理。Community Edition 采用 Apache-2.0 许可，自托管时需自带 provider API key，不捆绑模型；要求 Docker 与约 12 GB 磁盘，通过 Console 配置或直接调用 API 集成，支持 W3C Trace Context 追踪、Idempotency-Key 幂等重试与密钥脱敏。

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

- 实现 Unified Harness Protocol（UHP），提供 OpenAI Responses 兼容 API
- 37 种 harness 作为可插拔后端，通过 metadata.harness_id 切换
- 持久会话、流式进度、文件、取消与结构化失败处理
- 支持 W3C Trace Context 追踪、Idempotency-Key 幂等与密钥 vault 引用脱敏

## 适用场景

- 让产品通过一个 API 调用多种编码 agent harness
- 在同一任务上对比不同 harness 与模型配置的成本和延迟
- 自托管运行 agent 任务并保持会话、文件与执行记录
- 用 starter kit 生成幻灯片、表格处理、仪表盘 SQL 等输出

## 场景标签

`Agent 框架` `编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Build agent products without handling harness engineering.** HarnessRouter is the infrastructure layer that turns
> L26: HarnessRouter implements the Unified Harness Protocol (UHP) and provides an OpenAI Responses-compatible API, handli

## 星数曲线

```mermaid
xychart-beta
    title "HarnessRouter/harnessrouter 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4607 --> 4895
    line [4631, 4636, 4640, 4646, 4650, 4653, 4667, 4668, 4673, 4677, 4678, 4683, 4687, 4697, 4702, 4707, 4709, 4757, 4797, 4804, 4814, 4823, 4831, 4836, 4849, 4857, 4871]
```

2026-12-03 4,631 → 2027-01-01 4,871（+240）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `365920245a60` · [字段定义](../../DATASET.md)*
