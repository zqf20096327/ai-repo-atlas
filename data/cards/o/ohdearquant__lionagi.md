# ohdearquant/lionagi

⭐ 412 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/ohdearquant/lionagi) · [官网](https://khive.ai) · 组织维护

**LLM 编排 Python 库：Branch/Session 管理会话与操作流**

面向与语言模型协作的程序提供的 Python 库：Branch 封装一次会话，保存消息、调用模型并按模型请求执行函数；Session 持有多个 Branch 并在其上运行操作图。关键机制包括：以 pydantic 模型为答案并自动重试格式不符的回答、支持任意注解函数与 MCP 工具、按轮次/时间/成本上限运行、并发执行无依赖的操作流、将请求与调用记录存于内存或 SQLite。1.x 为默认安装版本，2.0 为 beta（计划 2027 年 3 月发布 2.0.0 正式版）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Branch/Session 双抽象：会话管理与操作图编排
- pydantic 模型作答案，格式不符自动重试
- 支持 MCP 工具与任意注解函数
- 运行上限控制：轮次、时间与成本

## 适用场景

- 构建需要函数调用的多会话 LLM 程序
- 以操作图方式并发编排多个模型调用
- 需要把模型调用记录落盘到 SQLite 的应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: lionagi is a Python library for programs that work with language models. A `Branch` is one conversation: it keeps
> L9: the messages, asks the model, and calls your functions when the model asks for them. A `Session` holds several
> L53: - **Flows.** A graph of operations, run at the same time where they do not depend on each other.

## 星数曲线

```mermaid
xychart-beta
    title "ohdearquant/lionagi 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-18", "2026-12-29"]
    y-axis "stars" 411 --> 414
    line [413, 412, 412]
```

2026-11-30 413 → 2026-12-29 412（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6c9c7f33cd40` · [字段定义](../../DATASET.md)*
