# TGYD-helige/pi

⭐ 100 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/TGYD-helige/pi) · 组织维护

**Pi AI-agent 运行时的可插拔 MCP 工具扩展包集合**

面向 Pi 运行时应用的共享 TypeScript 包 monorepo，包含核心包（类型契约、JSON/MySQL 持久化适配器）与扩展包：以 MCP 形式向 LLM 暴露可调用工具，覆盖飞书/企微/钉钉工作区集成、浏览器与桌面自动化、持久记忆、遥测（Langfuse/OpenTelemetry）、定时任务、图像/视频生成、Web 访问、安全策略与团队协作。包为 ESM-only，发布于 @amaster.ai npm scope；宿主应用需自行提供 HTTP 路由、认证与模型运行时配置。要求 Node.js >=24 与 pnpm。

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

- 17 个扩展包经 MCP 暴露 LLM 可调用工具，经 pi.extensions 字段被 Pi 加载
- 覆盖飞书/企微/钉钉工作区集成与浏览器/桌面自动化
- pi-telemetry 提供 Langfuse、Arize Phoenix、OpenTelemetry 导出器
- pi-image-gen 支持多图像生成提供方及自定义提供方

## 适用场景

- 为 Pi Agent 添加飞书/企微/钉钉等 IM 工作区工具
- 给 agent 配置持久记忆、定时任务与安全策略
- 通过遥测包追踪 agent 的 token/成本与链路

## 场景标签

`浏览器自动化` `GUI 自动化` `图像生成` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L9: This repository contains the open-source runtime contracts, adapters, and orchestration helpers that are consumed by
> L34: Core packages provide types and persistence used by every host application. Extension packages declare their Pi run
> L36: Every package is ESM-only and published under the `@amaster.ai` npm scope.

## 星数曲线

```mermaid
xychart-beta
    title "TGYD-helige/pi 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-07", "2026-12-18", "2026-12-22", "2026-12-30"]
    y-axis "stars" 96 --> 101
    line [97, 98, 99, 100, 100]
```

2026-12-01 97 → 2026-12-30 100（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `56c97112344d` · [字段定义](../../DATASET.md)*
