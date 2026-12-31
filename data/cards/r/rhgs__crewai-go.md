# rhgs/crewai-go

⭐ 19 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/rhgs/crewai-go) · [官网](https://pkg.go.dev/github.com/rhgs/crewai-go) · 个人维护

**Go 版多智能体编排框架：组装协作 agent 完成复杂任务**

CrewAI 框架的 Go 语言移植版，仅依赖标准库。核心概念为 Agent/Task/Crew/Tool/LLM，支持 Sequential（DAG）、Hierarchical、Staged 三种编排流程及异步并行。工具调用默认走文本 ReAct 协议，可切换为 OpenAI/Anthropic/Ollama/xAI 的原生 function calling；任务输出可要求 JSON Schema 校验并带守卫拦截；提供任务间 Memory（FileStore/embeddings 召回）、类型化 Flow 事件驱动运行器、流式输出、token 用量统计与可注入的结构化日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅依赖 Go 标准库，零外部依赖
- 三种编排流程：Sequential/DAG、Hierarchical、Staged
- ReAct 文本协议与提供商原生 function calling 双模式
- JSON Schema 校验、Guardrail 拦截、Fact 溯源与 SSRF 防护

## 适用场景

- 用 Go 编排多个分工 agent 协作完成研究/生成任务
- 接入 OpenAI 兼容接口或本地 Ollama 运行 agent 团队
- 需要结构化输出与工具调用可观测性的 agent 工程

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: `crewai-go` is an idiomatic Go port of the CrewAI framework. It lets you assemble teams (_crews_) of agents with di
> L133: |Provider|Package|Authentication|

## 星数曲线

```mermaid
xychart-beta
    title "rhgs/crewai-go 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-13", "2026-12-28", "2026-12-31"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-12-02 16 → 2026-12-31 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `66cf1727ec5b` · [字段定义](../../DATASET.md)*
