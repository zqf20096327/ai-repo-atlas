# LofiSu/LofiBot

⭐ 168 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/LofiSu/LofiBot) · 个人维护 · 中文 README

**本地 TypeScript AI agent：把消息与定时事件转为任务**

LofiBot 是本地运行的 TypeScript agent：Router 维持对话进程，Workers 在独立会话中执行任务，SQLite 持久化任务状态以支持重启恢复。输入来源包括 CLI、Feishu、iMessage、GitHub 与 A2A；定时触发与渠道消息共用同一入口。提供跨会话的 scoped notes 记忆机制，可用 pnpm lofibot memory 检查索引或读取历史快照。运行需 Node.js 22+、pnpm 与 OpenAI 兼容模型；另有 Rune 桌面客户端连接同一 Agent 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Router/Workers 架构：任务在独立会话中运行，结果由 Outbox 投递
- SQLite 持久化任务状态，重启后可恢复
- 跨会话记忆：自动整合 scoped notes，可导出历史快照
- 多渠道接入：CLI、Feishu、iMessage、GitHub、A2A

## 适用场景

- 把飞书/iMessage 等渠道消息自动转化为待执行任务
- 配置定时触发任务并由本地 agent 后台执行
- 用桌面客户端与本地 agent 对话

## 场景标签

`AI 助手` `Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: LofiBot is a local TypeScript agent that turns messages and scheduled events into tasks. Its Router keeps the conver
> L11: Requires Node.js 22+, pnpm, and an OpenAI-compatible model. Replace the example values with your model settings.
> L24: ## Architecture

## 星数曲线

```mermaid
xychart-beta
    title "LofiSu/LofiBot 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 161 --> 169
    line [162, 166, 168, 168]
```

2026-11-29 162 → 2026-12-05 168（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `74b2873bbe5e` · [字段定义](../../DATASET.md)*
