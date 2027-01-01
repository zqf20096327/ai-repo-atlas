# TGYD-helige/pi

⭐ 100 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/TGYD-helige/pi) · 组织维护 · 中文 README

**为 Pi AI-agent 运行时提供 MCP 工具扩展包**

面向 Pi Agent 运行时的 TypeScript 包集合（@amaster.ai npm scope，ESM-only，monorepo）：核心包提供运行时类型契约与 JSON/MySQL-Prisma 持久化适配器，扩展包通过 MCP 暴露 LLM 可调用工具，覆盖 Lark/WeCom/钉钉工作台集成、浏览器与桌面自动化、持久记忆（含 Mem0）、任务调度、图像与视频生成、Web 访问、遥测（Langfuse/Phoenix/OpenTelemetry）及安全策略。宿主应用负责路由、认证与模型运行时配置。要求 Node.js >=24 与 pnpm，通过 pi install 或 npm/pnpm 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 暴露 LLM 可调用工具的 17 个扩展包
- Lark/WeCom/钉钉工作台 CLI 集成（日历、文档、表格、审批等）
- 遥测导出支持 Langfuse、Arize Phoenix 与 OpenTelemetry
- 图像生成支持多家 provider 与自定义接入

## 适用场景

- 为 Pi Agent 接入飞书/企微/钉钉工作台工具
- 给 agent 添加持久记忆与定时任务能力
- 为 agent 运行时接入成本与链路遥测

## 场景标签

`浏览器自动化` `GUI 自动化` `LLM 可观测性` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L9: This repository contains the open-source runtime contracts, adapters, and orchestration helpers that are consumed by
> L34: Core packages provide types and persistence used by every host application. Extension packages declare their Pi run
> L9: This repository contains the open-source runtime contracts, adapters, and orchestration helpers that are consumed by
> L34: Core packages provide types and persistence used by every host application. Extension packages declare their Pi run

## 星数曲线

```mermaid
xychart-beta
    title "TGYD-helige/pi 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-18", "2026-12-22", "2027-01-01"]
    y-axis "stars" 96 --> 101
    line [97, 98, 99, 100, 100]
```

2026-12-03 97 → 2027-01-01 100（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `05377d770a80` · [字段定义](../../DATASET.md)*
