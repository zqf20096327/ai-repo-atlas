# TGYD-helige/pi

⭐ 97 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/TGYD-helige/pi) · 组织维护

**Pi agent 运行时的可插拔 MCP 工具扩展包集合**

面向 Pi Agent 运行时的 TypeScript 包 monorepo，分 Core 与 Extension 两类：Core 提供运行时类型契约与 JSON/MySQL 持久化适配器；Extension 以 MCP 形式向 LLM 暴露可调用工具，覆盖飞书/企微/钉钉工作区集成、浏览器与桌面自动化、持久记忆、遥测、定时任务、图像/视频生成、Web 访问、安全策略等。宿主应用负责 HTTP 路由、认证与模型运行时配置；包以 ESM 发布于 @amaster.ai npm scope，需 Node.js ≥24 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Extension 包经 package.json 的 pi.extensions 字段被 Pi 运行时加载
- 17 个扩展包覆盖 IM 集成、自动化、记忆、遥测、生成等能力
- 遥测支持 Langfuse、Arize Phoenix 与 OpenTelemetry 导出
- Pi 0.99+ 工具错误转为结构化对象（error.code/message）

## 适用场景

- 为 Pi Agent 接入飞书/企微/钉钉工作区工具
- 给 agent 增加浏览器与桌面自动化能力
- 为 agent 应用添加持久记忆与定时任务
- 统一采集 agent 运行遥测与成本核算

## 场景标签

`浏览器自动化` `GUI 自动化` `图像生成` `LLM 可观测性` · 领域:效率与自动化

## 证据(README 行号)

> L9: This repository contains the open-source runtime contracts, adapters, and orchestration helpers that are consumed by
> L34: Core packages provide types and persistence used by every host application. Extension packages declare their Pi run
> L19: |Extension|`@amaster.ai/pi-task-scheduler`|Cron-based scheduled task management with LLM-callable tools.|

## 星数曲线

```mermaid
xychart-beta
    title "TGYD-helige/pi 星数(近 13 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 83 --> 98
    line [84, 85, 87, 88, 89, 90, 84, 92, 93, 94, 95, 97, 97]
```

2026-10-27 84 → 2026-11-29 97（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `11114d8ecc8a` · [字段定义](../../DATASET.md)*
