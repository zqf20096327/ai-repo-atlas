# openai/swarm

⭐ 22,409 · Python · MIT · 推送 2026-04-15 · [GitHub](https://github.com/openai/swarm) · 组织维护

**面向开发者的轻量多 Agent 编排教学框架**

OpenAI 团队维护的实验性教育框架，用于探索多 Agent 编排模式。核心机制为 Agent（封装 instructions 与 functions）和 handoffs（通过函数返回值转移执行权）两个原语；client.run() 实现补全-工具执行-换 Agent-更新上下文的循环，函数自动转 JSON Schema，支持流式输出与 REPL 调试循环。完全基于 Chat Completions API，无状态运行，默认模型 gpt-4o。README 明确其已被 OpenAI Agents SDK 取代，生产场景建议迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`declining` — 距上次 push 185.6 天,年发版 0,14 位贡献者
- 涨星:近 1 天 **+2**(自 20261016 起算)
- 安装:pypi 包 `git` 月下载无数据

## 能力要点

- Agent 与 handoffs 两个原语表达多 Agent 编排
- 函数自动转换为 Chat Completions tools 的 JSON Schema
- 基于 Chat Completions API 的无状态设计
- 提供 airline、support_bot、triage_agent 等 6 组示例

## 适用场景

- 学习多 Agent 编排与 handoff 模式
- 构建客户服务分流/多 Agent 协作原型
- 在本地 REPL 中流式调试 Agent 对话

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: > Swarm is now replaced by the OpenAI Agents SDK, which is a production-ready evolution of Swarm. The Agents SDK fea
> L43: Swarm focuses on making agent **coordination** and **execution** lightweight, highly controllable, and easily testa
> L56: The Assistants API is a great option for developers looking for fully-hosted threads and built in memory management

## 星数曲线

```mermaid
xychart-beta
    title "openai/swarm 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22165 --> 22431
    line [22187, 22195, 22196, 22200, 22205, 22210, 22218, 22276, 22284, 22292, 22294, 22303, 22316, 22321, 22327, 22333, 22332, 22335, 22345, 22351, 22358, 22365, 22370, 22377, 22387, 22409, 22409]
```

2026-12-02 22,187 → 2027-01-01 22,409（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-18 · 置信度 high · 依据 README sha `d4d9ef450cc7` · [字段定义](../../DATASET.md)*
