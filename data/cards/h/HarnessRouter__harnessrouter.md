# HarnessRouter/harnessrouter

⭐ 4,932 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/HarnessRouter/harnessrouter) · [官网](https://harnessrouter.ai/) · 组织维护

**为开发者提供统一 API 接入多种 agent harness 的自托管基础设施**

自托管的 agent harness 统一接口层，实现 Unified Harness Protocol (UHP) 并提供 OpenAI Responses 兼容 API，将 Codex、Claude Code 等 38 种 harness 作为可插拔后端，支持持久会话、流式进度、文件传输、任务取消、幂等重试与结构化错误处理。通过 Docker 部署，自带 Console 控制台与 Bring-your-own-key 模型接入；定位为 Community Edition，另有托管 Cloud 版本。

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
- 列出 38 种 harness 后端（Codex/Claude Code/Hermes 等），支持矩阵标注 provider 覆盖
- 会话持久化、SSE 流式、文件上传/输出、Idempotency-Key 幂等重试、W3C Trace 透传
- 通过 HR_BACKENDS 按需安装 harness CLI，内置 OpenAPI 文档

## 适用场景

- 在产品后端通过单一 API 调用多种 coding agent
- 统一管理多 harness 的会话、文件与任务状态
- 为幻灯片/表格/仪表盘类知识型任务接入 agent 后端

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: The unified interface for agent harnesses.
> L16: **Build agent products without handling harness engineering.** HarnessRouter is the infrastructure layer that turns
> L26: HarnessRouter implements the Unified Harness Protocol (UHP) and provides an OpenAI Responses-compatible API, handli

## 星数曲线

```mermaid
xychart-beta
    title "HarnessRouter/harnessrouter 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4613 --> 4894
    line [4636, 4640, 4646, 4650, 4653, 4667, 4668, 4673, 4677, 4678, 4683, 4687, 4697, 4702, 4707, 4709, 4757, 4797, 4804, 4814, 4823, 4831, 4836, 4849, 4857, 4871, 4871]
```

2026-12-04 4,636 → 2027-01-02 4,871（+235）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7b9b6d5d9186` · [字段定义](../../DATASET.md)*
