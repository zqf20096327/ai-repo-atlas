# cocoyes/zhizhi-agent-runtime

⭐ 180 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/cocoyes/zhizhi-agent-runtime) · [官网](https://deepyou.top) · 个人维护 · 中文 README

**Go 语言的 AI Agent 构建运行时，管理工具调用与多步规划**

一个用于构建 AI Agent 的 Go 运行时库：开发者接入模型端点并把业务 Go 函数注册为类型化工具，运行时负责工具执行、预算控制、审批检查点和执行证据记录。支持 ReAct 工具循环、带依赖图与并行执行的 Plan-and-Execute、MCP 服务器接入、本地 Skill 按需加载，Skill Python 脚本可在一次性 Docker 容器中运行，并提供 JSONL/OpenTelemetry 观测。要求 Go 1.25+ 与支持工具调用的模型端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将类型化 Go 函数注册为工具，schema 自动反射并在运行时校验
- 复杂模式构建依赖图，并行执行独立步骤，预算内可重规划
- MCP 服务器懒加载接入，Skill 按 skills.search/skills.invoke 按需发现
- 预算/审批/护栏/检查点恢复与 JSONL、OpenTelemetry 可观测

## 适用场景

- 在 Go 服务中构建带流式输出与函数调用的对话助手
- 编排需要多步依赖、并行执行与失败恢复的自动化任务
- 接入 MCP 服务器与本地 Skill 扩展 Agent 能力
- 对副作用工具做审批检查点并留存执行证据

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Zhizhi (知枝) is a Go runtime for building AI Agents. Connect a model, register your business functions as tools, and
> L13: Use it inside a Go service, assistant, or automation application. You supply the model and business integrations; Z

## 星数曲线

```mermaid
xychart-beta
    title "cocoyes/zhizhi-agent-runtime 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-24"]
    y-axis "stars" 179 --> 187
    line [184, 186, 185, 184, 183, 181, 180, 180]
```

2026-11-25 184 → 2026-12-24 180（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `38e51dc57f0a` · [字段定义](../../DATASET.md)*
