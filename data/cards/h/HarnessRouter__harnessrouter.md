# HarnessRouter/harnessrouter

⭐ 4,697 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/HarnessRouter/harnessrouter) · [官网](https://harnessrouter.ai/) · 组织维护

**自托管的 agent harness 统一接口：一个 API 调用多种编码 agent**

面向产品开发者的基础设施层，将 Codex、Claude Code、Hermes 等 35 个 agent harness 转为可插拔后端：实现 Unified Harness Protocol（UHP），提供 OpenAI Responses 兼容 API，处理持久会话、流式进度、文件传输、任务取消与结构化错误。社区版以 Docker 镜像自托管，用户自带模型 provider key，无内置模型；W3C Trace Context 跟踪与 Idempotency-Key 幂等重试为 API 内置机制。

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

- 实现 UHP 协议并提供 OpenAI Responses 兼容 API
- 支持 35 个 harness 基座作为可插拔后端
- W3C Trace Context 跨系统跟踪与 Idempotency-Key 幂等重试
- 机密引用（vault:/headers）在响应、流与记录中脱敏

## 适用场景

- 产品后端通过一个 API 集成并切换多种编码 agent
- 为用户内容生成、数据分析等知识工作构建 agent 功能
- 同一任务在不同 harness×模型配置间比较成本与延迟

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8: The unified interface for agent harnesses.
> L16: **Build agent products without handling harness engineering.** HarnessRouter is the infrastructure layer that turns
> L26: HarnessRouter implements the Unified Harness Protocol (UHP) and provides an OpenAI Responses-compatible API, handli

## 星数曲线

```mermaid
xychart-beta
    title "HarnessRouter/harnessrouter 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 4343 --> 4718
    line [4374, 4380, 4390, 4394, 4400, 4407, 4472, 4519, 4559, 4583, 4589, 4606, 4610, 4631, 4636, 4640, 4646, 4650, 4653, 4667, 4668, 4673, 4677, 4678, 4683, 4687]
```

2026-11-18 4,374 → 2026-12-17 4,687（+313）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `eece74910d7e` · [字段定义](../../DATASET.md)*
