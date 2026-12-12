# HarnessRouter/harnessrouter

⭐ 4,673 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/HarnessRouter/harnessrouter) · [官网](https://harnessrouter.ai/) · 组织维护

**让开发者在自托管环境通过统一 API 运行多个 agent harness**

提供 agent harness 的统一接口层：将 Codex、Claude Code、Hermes 等已有 harness 封装为可插拔后端，实现 Unified Harness Protocol（UHP）与 OpenAI Responses 兼容 API，覆盖持久会话、流式进度、文件、取消与结构化失败处理。面向要在自身产品中运行 agent 任务的开发者，通过 Docker 自托管，自带 provider API key 配置、控制台与幂等重试、W3C Trace Context 链路追踪等机制。不捆绑模型或试用 key，需自备约 4GB 磁盘与 provider key。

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
- 支持 34 种 harness 基座作为可插拔后端，通过 metadata.harness_id 切换
- 幂等键重试机制：同 key 请求不重复执行任务
- W3C Trace Context 链路关联与敏感值引用/脱敏（env map、vault:）

## 适用场景

- 在自己的产品后端接入 agent 任务，统一管理多个 harness
- 在自托管基础设施上用自带 provider key 运行 agent
- 用 Slides/Sheets/Dashboards 等 Starter Kit 构建知识工作自动化功能

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Build agent products without handling harness engineering.** HarnessRouter is the infrastructure layer that turns
> L26: HarnessRouter implements the Unified Harness Protocol (UHP) and provides an OpenAI Responses-compatible API, handli

## 星数曲线

```mermaid
xychart-beta
    title "HarnessRouter/harnessrouter 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 4322 --> 4699
    line [4353, 4360, 4363, 4372, 4374, 4380, 4390, 4394, 4400, 4407, 4472, 4519, 4559, 4583, 4589, 4606, 4610, 4631, 4636, 4640, 4646, 4650, 4653, 4667, 4668]
```

2026-11-13 4,353 → 2026-12-12 4,668（+315）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b930a27cd3a7` · [字段定义](../../DATASET.md)*
