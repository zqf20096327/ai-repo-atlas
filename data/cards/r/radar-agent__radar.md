# radar-agent/radar

⭐ 7 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/radar-agent/radar) · [官网](https://radar-agent.dev) · 组织维护

**编排多个编码 AI agent 接管开发任务的本地工作台**

以 Node CLI 形式分发的工作管理平台：用户建立带优先级与阻塞关系的工单图，纯代码调度器在阻塞解除后于固定检出池的独立分支上启动 agent；支持四种 agent CLI（Claude Code、Codex、pi、Grok Build）与订阅/API key/自运行模型三种连接方式，额度用尽自动切换。内置评审 agent 与校验门、策略引擎拦截每个工具调用（禁止 git push、限制写入范围）、SQLite 追加日志记录全部事件与花费。macOS 优先，Windows 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 工单阻塞图驱动调度，纯代码 conductor 不消耗模型调用
- 四种 agent harness 可配多模型与降级切换，每连接可设支出上限
- 策略引擎逐次拦截工具调用并记录全部拒绝日志，无遥测
- 本地记忆系统：笔记/信念带证据，规则仅由用户接受

## 适用场景

- 把带阻塞依赖的多个开发工单交给 agent 并行推进
- 在 PR 合并前强制经过评审与校验环节
- 在本地机器上审计每个任务的花费与数据流向

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: Radar is a place to organize what you're working on, and a team of AI agents that moves it forward.
> L13: For developers: Radar drives **Claude Code**, **Codex**, **pi** and **Grok Build** on a subscription, an API key or

## 星数曲线

```mermaid
xychart-beta
    title "radar-agent/radar 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-18", "2026-12-26", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 7, 7]
```

2026-12-10 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0abf86cb9952` · [字段定义](../../DATASET.md)*
