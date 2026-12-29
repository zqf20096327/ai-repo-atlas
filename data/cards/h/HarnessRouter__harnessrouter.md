# HarnessRouter/harnessrouter

⭐ 4,836 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/HarnessRouter/harnessrouter) · [官网](https://harnessrouter.ai/) · 组织维护

**自托管的 agent harness 统一接口：一个 API 运行多种编码 agent**

面向在产品中集成 agent 能力的开发者，将 Codex、Claude Code 等现有 harness 转为可插拔的 agent 后端。实现 Unified Harness Protocol (UHP)，提供 OpenAI Responses 兼容 API，处理持久会话、流式进度、文件、任务取消、幂等重试与结构化失败。以 Docker 镜像自托管运行，自带 Console 与 API 网关；模型请求需用户自带 provider API key，产品本身不捆绑模型。README 列出 35 个受支持的 harness 基座，并提供幻灯片、表格、看板、视频四类入门套件。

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

- 实现 Unified Harness Protocol，提供 OpenAI Responses 兼容 API
- 支持 35 个 harness 基座，通过 metadata.harness_id 切换
- 持久会话、流式进度、文件传输、取消与幂等重试（Idempotency-Key）
- W3C Trace Context 追踪与密钥引用脱敏机制

## 适用场景

- 在我的产品后端接入多个编码 agent 而无需逐个适配
- 自托管部署，用自己的模型 key 控制成本与基础设施
- 同一任务在不同 harness 与模型配置间切换对比
- 为知识型工作（内容生成、数据分析）集成 agent 功能

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Build agent products without handling harness engineering.** HarnessRouter is the infrastructure layer that turns
> L26: HarnessRouter implements the Unified Harness Protocol (UHP) and provides an OpenAI Responses-compatible API, handli

## 星数曲线

```mermaid
xychart-beta
    title "HarnessRouter/harnessrouter 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 4583 --> 4859
    line [4606, 4610, 4631, 4636, 4640, 4646, 4650, 4653, 4667, 4668, 4673, 4677, 4678, 4683, 4687, 4697, 4702, 4707, 4709, 4757, 4797, 4804, 4814, 4823, 4831, 4836, 4836]
```

2026-11-30 4,606 → 2026-12-29 4,836（+230）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3c144807224b` · [字段定义](../../DATASET.md)*
