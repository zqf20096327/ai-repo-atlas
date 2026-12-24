# HarnessRouter/harnessrouter

⭐ 4,804 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/HarnessRouter/harnessrouter) · [官网](https://harnessrouter.ai/) · 组织维护

**自托管 agent harness 统一接口：一个 API 运行多编码 Agent**

Community Edition 以 Docker 镜像自托管，实现 Unified Harness Protocol（UHP），将 Codex、Claude Code、Hermes 等 36 个 agent harness 封装为可插拔后端，提供 OpenAI Responses 兼容 API，支持持久会话、流式进度、文件收发、任务取消、幂等重试与结构化错误。用户自带模型 provider API key（BYOK），通过 Console 配置 agent 并经 /v1/responses 集成到产品后端；不含捆绑模型，首次启动需安装各 harness CLI（约 12 GB 磁盘）。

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

- 实现 UHP 协议，36 个 harness 作为可插拔 agent 后端
- OpenAI Responses 兼容 API：流式、会话、文件、取消、幂等键
- W3C Trace Context 串联调用方与任务的模型调用链路
- vault/env 引用机制对敏感值做输出脱敏

## 适用场景

- 产品后端通过一个 API 调用多个 agent harness 并可切换
- 以 BYOK 方式在自有基础设施上自托管 agent 任务执行
- 用幂等键与 trace 头对接已有服务的重试与可观测性体系

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Build agent products without handling harness engineering.** HarnessRouter is the infrastructure layer that turns
> L26: HarnessRouter implements the Unified Harness Protocol (UHP) and provides an OpenAI Responses-compatible API, handli

## 星数曲线

```mermaid
xychart-beta
    title "HarnessRouter/harnessrouter 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4439 --> 4837
    line [4472, 4519, 4559, 4583, 4589, 4606, 4610, 4631, 4636, 4640, 4646, 4650, 4653, 4667, 4668, 4673, 4677, 4678, 4683, 4687, 4697, 4702, 4707, 4709, 4757, 4797, 4804]
```

2026-11-25 4,472 → 2026-12-24 4,804（+332）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `595212e98a15` · [字段定义](../../DATASET.md)*
