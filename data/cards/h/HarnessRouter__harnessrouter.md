# HarnessRouter/harnessrouter

⭐ 4,797 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/HarnessRouter/harnessrouter) · [官网](https://harnessrouter.ai/) · 组织维护

**将多种 agent harness 统一为一个自托管 API 的基础设施层**

自托管（社区版，Apache-2.0）的 agent harness 统一接口：实现 Unified Harness Protocol（UHP）并提供 OpenAI Responses 兼容 API，将 Codex、Claude Code 等 harness 转为可插拔后端。提供持久会话、流式进度、文件与产物、任务取消、幂等重试、结构化失败处理与 W3C Trace 上下文透传。需 Docker、约 4 GB 磁盘与自有 provider API key，不内置模型或试用 key；通过 Console 管理配置，经 metadata.harness_id 选择 harness。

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

- 实现 UHP 协议，提供 OpenAI Responses 兼容 API
- 声明支持 36 个 harness 基座（Codex、Claude Code、Hermes 等）
- 持久会话、流式、文件、取消、幂等重试与结构化错误
- secret 引用（$headers/vault:）在输出、流、trace 与记录中做脱敏

## 适用场景

- 产品后端通过一个 API 调用多种 coding agent harness 执行任务
- 在同一任务上切换 harness 与模型配置以控制成本和延迟
- 为产品接入幻灯片、表格、仪表盘、视频等 agent 能力

## 场景标签

`Agent 框架` `编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Build agent products without handling harness engineering.** HarnessRouter is the infrastructure layer that turns
> L26: HarnessRouter implements the Unified Harness Protocol (UHP) and provides an OpenAI Responses-compatible API, handli

## 星数曲线

```mermaid
xychart-beta
    title "HarnessRouter/harnessrouter 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4368 --> 4836
    line [4407, 4472, 4519, 4559, 4583, 4589, 4606, 4610, 4631, 4636, 4640, 4646, 4650, 4653, 4667, 4668, 4673, 4677, 4678, 4683, 4687, 4697, 4702, 4707, 4709, 4757, 4797]
```

2026-11-24 4,407 → 2026-12-23 4,797（+390）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `82b58867877b` · [字段定义](../../DATASET.md)*
