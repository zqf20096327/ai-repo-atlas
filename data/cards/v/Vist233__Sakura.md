# Vist233/Sakura

⭐ 23 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Vist233/Sakura) · [官网](https://sakura.zhangyvjing.com) · 个人维护

**TypeScript 可嵌入编码 agent 框架：组装专属编码代理**

面向 TypeScript 开发者的可组合、可嵌入编码 agent harness：提供完整 agent 循环、会话日志、上下文压缩、崩溃恢复等公共机制，开发者按需替换工具、环境与执行策略。核心模块分为 kernel/llm/env/session 与插件（review、redaction、limits、sub-agents、MCP 客户端等），通过 createAgent/compose 组装，构建时检查依赖边界。本地、SSH、Docker 是执行环境而非沙箱；不支持调度 agent 与资源配额。另附基于此 SDK 的终端 agent sakuracode。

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

- 可组合插件体系：review/redaction/limits/agents 等 11 个插件，经八个 hook 接入
- append-only 会话文件支持崩溃恢复、rewindTo 分支与 fork
- 本地/SSH/Docker 三种执行环境，子代理继承父级插件
- 兼容任何 OpenAI 风格 Chat Completions（流式+tool calls）端点，附 MCP stdio 客户端

## 适用场景

- 在实验平台里同时运行多个编码 agent
- 为应用内嵌一个只读代码审查 agent
- 让 agent 通过 SSH 在远程机器上执行工具
- 构建只有测试全部通过才算完成的自动修复 agent

## 场景标签

`Agent 框架` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L13: Sakura is a composable, embeddable coding agent harness for TypeScript. Start with a complete agent, then define th
> L108: Assembly   createAgent · corePlugins · compose

## 星数曲线

```mermaid
xychart-beta
    title "Vist233/Sakura 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a4447aff3aa0` · [字段定义](../../DATASET.md)*
