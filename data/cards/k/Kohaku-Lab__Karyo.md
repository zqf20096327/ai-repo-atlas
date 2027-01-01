# Kohaku-Lab/Karyo

⭐ 6 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Kohaku-Lab/Karyo) · [官网](https://karyo.kohaku-lab.org) · 组织维护 · 中文 README

**面向开发者的 agent 循环库：编排模型请求与工具执行顺序**

用 Rust 编写、支持 Python/TypeScript/JavaScript/Rust/C 五种语言的库，负责 agent 循环的编排：请求模型、执行工具调用、返回结果、再次请求。使用者的代码自行调用模型与运行工具，Karyo 通过 want（请求）逐步推进，处理调用顺序、中断、工具运行时的新消息、会话分支与磁盘记录续跑。不含模型客户端、工具、提示词或界面；需要现成插件、子代理或 Web 页面时转向同组织 KohakuTerrarium。经 PyPI、npm、crates.io 发布，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单库覆盖 Python/TypeScript/JavaScript/Rust/C，Rust 实现无依赖
- 工具运行时新消息即时读取、后台调用与停止通知机制
- 会话落盘：程序被杀后恢复且不重复运行已开始的调用
- 会话分支/编辑/摘要不可变共享，整轮开销 0.11 ms（自测数据）

## 适用场景

- 用自己偏好的语言与模型客户端搭建 agent 循环
- 需要 agent 会话持久化并在程序重启后续跑
- 构建需要并发工具调用与运行中消息插入的 agent 程序

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The agent loop, as a library. For Python, TypeScript and JavaScript, Rust and C. Written in Rust.
> L7: Karyo is a library that directs the loop of an agent: ask the model, run the tool calls it makes, send the results b
> L9: Your code calls the model and runs the tools; Karyo never does. It gives your code one request at a time, called a *

## 星数曲线

```mermaid
xychart-beta
    title "Kohaku-Lab/Karyo 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-27 4 → 2027-01-01 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f6fa4731d733` · [字段定义](../../DATASET.md)*
