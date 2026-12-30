# Raff-dev/goose

⭐ 16 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Raff-dev/goose) · 个人维护

**面向开发者的 LLM agent 对话式测试与调试库**

Goose 是 Python 库、CLI 与 Web 仪表盘的组合，用于测试和调试 LLM agent：用户将 Goose 指向自己的 query 函数，用 goose.case(...) 编写测试，通过自然语言期望描述验证 agent 行为，断言工具调用结果，并检查消息、工具调用、工具输出与验证结果的完整执行轨迹。仪表盘支持运行与排队测试、调用工具、与 agent 实时聊天，提供热重载。提供框架无关路径与 LangChain/LangGraph 集成两种路径。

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

- 自然语言期望描述用于验证 agent 行为
- 工具调用断言与完整执行轨迹检查
- 仪表盘内实时聊天与热重载
- 提供 goose init 脚手架生成 gooseapp/ 目录结构

## 适用场景

- 为 LLM agent 编写可重复的对话式测试用例
- 开发过程中在仪表盘与 agent 实时对话迭代
- 检查 agent 实际调用了哪些工具及其输出
- 在既有 Python 应用或 LangChain agent 上集成测试

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12:  Goose is a Python library, CLI, and web dashboard for testing and debugging LLM agents.
> L26: - **Natural-language expectations** – Describe the behavior you want and let Goose validate it.

## 星数曲线

```mermaid
xychart-beta
    title "Raff-dev/goose 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-30 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `73411d419253` · [字段定义](../../DATASET.md)*
