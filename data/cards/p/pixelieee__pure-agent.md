# pixelieee/pure-agent

⭐ 3 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pixelieee/pure-agent) · [官网](https://pure-agent.dev) · 个人维护 · 中文 README

**极简提示词的终端编程 agent，由模型自身能力驱动**

一个 TypeScript 编写的终端 CLI 编码 agent，宣称 harness 只做模型无法自做的事（查看代码、执行操作、权限控制），系统提示词仅数行且逐字公开，其余交给模型。每次编辑和命令前询问用户，无遥测。发布为单文件 npm 包，支持 OpenAI/Anthropic API key。同时提供 @pure-agent 系列包（核心循环、模型适配层、TUI、多 agent 协作、MCP 客户端、基准测试）供构建自己的 agent。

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

- 系统提示词逐字公开，仅含最少指令
- 支持 Anthropic 与 OpenAI Responses/Chat Completions 适配器
- 每次编辑和命令前请求用户许可
- @pure-agent 系列包可构建自有 agent，含多 agent 协作与 MCP 客户端

## 适用场景

- 在终端中让 agent 直接读写代码库
- 基于 @pure-agent/core 构建自己的 agent
- 用 pure-bench 在自建任务上运行 agent 测试

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The model, unfiltered.** A coding agent powered purely by the model.
> L57: `pure` is built on `@pure-agent/core` and `@pure-agent/ai`, which you can use to build your own agent.
> L61: |`@pure-agent/ai`|Talking to models: message types, the `Provider` interface, Anthropic, OpenAI Responses and Chat 

## 星数曲线

```mermaid
xychart-beta
    title "pixelieee/pure-agent 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6bd484a5875a` · [字段定义](../../DATASET.md)*
