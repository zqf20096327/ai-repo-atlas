# HarnessRouter/harnessrouter

⭐ 4,823 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/HarnessRouter/harnessrouter) · [官网](https://harnessrouter.ai/) · 组织维护

**自托管网关：让产品经统一 API 调用多种 agent harness**

面向构建 agent 产品的开发者，把 Codex、Claude Code、Hermes、Pi 等多个 agent harness 统一为可插拔后端：实现 Unified Harness Protocol（UHP），提供 OpenAI Responses 兼容 API，支持持久会话、流式进度、文件传输、任务取消、幂等重试与结构化失败处理。以 Docker 镜像自托管运行（约需 12GB 磁盘），自带 Console 控制台，用户需自备模型 provider API key，不内置模型。声称支持 35 个 harness 基座，并提供任务追踪（W3C Trace Context）与密钥脱敏机制。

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
- 统一管理 35 个 agent harness 基座，通过 metadata.harness_id 切换
- 支持持久会话、流式 SSE、文件上传下载、任务取消与 Idempotency-Key 幂等重试
- 密钥经 vault 引用注入并在输出/流/追踪记录中脱敏

## 适用场景

- 在产品后端接入多个 coding agent harness 而无需逐一集成
- 同一任务下对比切换不同 harness 与模型配置
- 自托管环境用自己的 API key 运行 agent 任务

## 场景标签

`Agent 框架` `编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Build agent products without handling harness engineering.** HarnessRouter is the infrastructure layer that turns
> L26: HarnessRouter implements the Unified Harness Protocol (UHP) and provides an OpenAI Responses-compatible API, handli

## 星数曲线

```mermaid
xychart-beta
    title "HarnessRouter/harnessrouter 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4533 --> 4849
    line [4559, 4583, 4589, 4606, 4610, 4631, 4636, 4640, 4646, 4650, 4653, 4667, 4668, 4673, 4677, 4678, 4683, 4687, 4697, 4702, 4707, 4709, 4757, 4797, 4804, 4814, 4823]
```

2026-11-27 4,559 → 2026-12-26 4,823（+264）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `69e2ce5ac4d5` · [字段定义](../../DATASET.md)*
