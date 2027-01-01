# lvdaxianer/nexum-AI

⭐ 3 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lvdaxianer/nexum-AI) · [官网](https://www.npmjs.com/package/nexum-ai) · 个人维护 · 中文 README

**给构建 agent 产品的团队提供可嵌入的 Agent 运行时**

Nexum 是一个 UI 无关、协议优先的可组合 Agent 运行时，将运行时语义、环境适配器、协议与用户界面分层隔离，同一 Agent 可复用于 Web、Desktop、TUI、CLI。关键机制包括：持久化收件箱与有序事件日志支持崩溃/断连后按 `lastSequence` 恢复；Core 层强制的工具调用权限审批协议；Skill 驱动的惰性 Function Calling 与 Session 级工具目录；内置需求编排插件生成并行子代理；模型注册表可通过 HTTP 热更新。运行于 Bun >=1.4.4，MIT 许可，需自带模型 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化 Session：崩溃、断连、部署后从有序事件日志恢复
- Core 层强制权限审批，危险工具调用暂停等待结构化决定
- 并行子代理（subagent/subagent_fork/subagent_collect）与持久化完成屏障
- 可嵌入 ChatSurface 组件，同一运行时输出 CLI/TUI/HTTP/SSE

## 适用场景

- 为自己的 agent 产品嵌入一个带权限审批与恢复能力的运行时
- 在同一 Agent 之上同时发布 CLI、TUI 和 Web 界面
- 需要任务在崩溃或部署后不丢进度地续跑的编排场景
- 通过 HTTP 热更新切换模型注册表而不用改代码重新部署

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: Nexum is a UI-agnostic, protocol-first, composable Agent Runtime. It separates
> L160: use out of the box. Nexum is an **embeddable, protocol-first Agent Runtime**
> L171: |Model providers|9 official adapters and 50 built-in presets for OpenAI (Responses), Anthropic (Messages), DeepSee

## 星数曲线

```mermaid
xychart-beta
    title "lvdaxianer/nexum-AI 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `747587db5b56` · [字段定义](../../DATASET.md)*
