# odtboun/app-harness

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/odtboun/app-harness) · [官网](https://leftspinai.com) · 组织维护

**移动应用 AI 功能的自托管后端：持久运行、用户隔离**

一个可自托管的 Rust 后端服务，为带 AI 功能与 agent 的移动应用提供执行层：持久化运行（步骤日志、定时器、审批、崩溃后恢复）、数据库级按用户隔离与哈希链审计账本、SSE 流式与断线重放、按用户计量与配额、去重的转化事件上报。provider 密钥保留在服务端不进设备，模型 provider 未配置 key 时为确定性 mock。通过 make 命令本地运行或 Docker 部署，附 Expo 演示应用、TypeScript/Swift 客户端 SDK 与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持久运行引擎：步骤日志、定时器、人工审批、崩溃后恢复
- 按用户隔离的内存与操作记录，哈希链审计账本可验证
- provider 密钥服务端托管，支持 OpenRouter、fal 与 BYOK
- 提供 Expo 演示应用、TypeScript 与 Swift 客户端 SDK

## 适用场景

- 为 iOS/Android 应用添加 AI 聊天或 agent 功能而无需自建网关
- 需要多步骤 AI 任务在应用关闭或后端崩溃后继续执行
- 要求每个用户的 AI 记忆与操作相互隔离并可审计
- 在服务端管理模型密钥并按用户计量成本与配额

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The self-hostable service behind mobile apps with AI features and agents.** One SDK instead of a
> L60: **Not** an agent framework, not a BaaS, not an MMP. It is the harness your agent runs on — you bring
> L49: A server-side execution layer a mobile app plugs into:

## 星数曲线

```mermaid
xychart-beta
    title "odtboun/app-harness 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5cf58e5fa86a` · [字段定义](../../DATASET.md)*
