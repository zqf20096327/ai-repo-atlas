# shibing624/agentica

⭐ 374 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/shibing624/agentica) · [官网](https://shibing624.github.io/agentica/) · 个人维护 · 中文 README

**开发者可用的多终端 AI Agent 框架，提供记忆与自进化技能**

一个可在本机运行的 AI Agent 工作台与框架，产品形态覆盖桌面应用、CLI、本地 Web、手机 IM 远程接入，并提供 Python 与 TypeScript SDK 供二次开发。核心机制包括：子任务并行与后台长程任务监控、自动沉淀长期记忆与可复用 Skill、上下文压缩与换窗管理、多模型切换。采用 Apache 2.0 协议，提供 macOS/Windows/Linux 安装包、PyPI 与 npm 发布渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面端、CLI、本地 Web 与微信/飞书/Telegram 等 IM 多端接入同一套会话
- 四层正交 Python SDK（llm/run/middleware-toolsets/presets）与 npm SDK
- 长期记忆自动沉淀为可复用 Skill，带 Pre-Commit 准入机制
- 子任务并行、后台进程与 agentica watch 事件驱动长程监控

## 适用场景

- 在终端里写代码、查 Bug 并多窗口并行处理任务
- 通过 Python/TypeScript SDK 将 agent 能力嵌入线上服务
- 出门在外用手机微信远程查看与指挥本机任务
- 多天实验中用事件驱动监控代替定时唤醒模型

## 场景标签

`Agent 框架` `Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L34: |**🐍 Python SDK v2 & 📦 npm SDK**|四层正交 Python SDK（`create_model`、`run`/`stream`/`Event`、`Middleware`、`Toolsets`、`Pre
> L130: 软件本身。同一套 agent harness，既是本机工作台（Desktop、CLI、Web、IM），也是可嵌入线上服务的 Python 与 TypeScript SDK：
> L144: Apache License 2.0

## 星数曲线

```mermaid
xychart-beta
    title "shibing624/agentica 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-28", "2026-12-29"]
    y-axis "stars" 366 --> 375
    line [368, 367, 368, 369, 371, 372, 373, 374, 374]
```

2026-11-30 368 → 2026-12-29 374（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `85a0eec5ac2e` · [字段定义](../../DATASET.md)*
