# The-Swarm-Corporation/swarms.cpp

⭐ 7 · C++ · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/The-Swarm-Corporation/swarms.cpp) · [官网](https://swarms.ai) · 组织维护

**C++20 多智能体框架 Swarms 的精简实现**

以 C++20 实现 Swarms 多智能体框架，面向无法携带 Python 运行时的场景（原生应用、游戏引擎、机器人栈、C++ 服务）。所有模型调用经单一 router，改一个模型字符串即可切换 20 余家 provider；其上提供 Agent、Conversation、SequentialWorkflow、ConcurrentWorkflow 与 Mixture of Agents 抽象，并发 agent 跑在真实线程上。唯一依赖 libcurl，错误以 Status 值返回而非异常，支持 CMake FetchContent 集成与自定义 provider 注册。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 router 切换 20 余家 provider，模型字符串即配置
- SequentialWorkflow / ConcurrentWorkflow / Mixture of Agents 等工作流抽象
- 仅依赖 libcurl，Status 错误处理，无全局配置
- 提供 mock_response 离线运行与框架开销基准数据

## 适用场景

- 在游戏引擎或机器人栈中嵌入多智能体工作流
- 用同一套调用代码在 Claude、GPT、Ollama 等后端间切换
- C++ 服务中运行顺序/并发 agent 流水线

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A minimal implementation of Swarms, the multi-agent framework, in C++20. It brings agents and multi-agent workflows 
> L5: Every model call goes through a single router, so an agent moves between Claude, GPT, Gemini, Llama on Groq, a local
> L127: ## Providers

## 星数曲线

```mermaid
xychart-beta
    title "The-Swarm-Corporation/swarms.cpp 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 8
    line [3, 5, 6, 7, 7]
```

2026-12-17 3 → 2026-12-30 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5c8f43ced7bd` · [字段定义](../../DATASET.md)*
