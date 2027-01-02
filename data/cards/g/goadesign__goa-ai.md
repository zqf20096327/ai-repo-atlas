# goadesign/goa-ai

⭐ 18 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/goadesign/goa-ai) · [官网](https://goa.design/docs/2-goa-ai/) · 组织维护

**Go 设计优先的 agent 开发框架：声明式生成 agent、MCP 与工具契约**

Goa-AI 是 Goa 框架的扩展，用 Go 编写设计声明后生成类型化代码：agent 工具、MCP 客户端/服务器、HTTP 与 gRPC API、JSON Schema 与校验逻辑。支持结构化模型输出、可组合提示词、无效工具调用纠正、人工审批中断、子 agent 编排、分布式工具注册表与分页大结果处理。运行时基于持久化工作流，快速入门示例无需模型 API key 即可运行确定性规划器。面向需要在 Go 服务中构建 agent 与 MCP 集成的工程师。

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

- 一次设计生成 agent 工具、MCP 客户端/服务器与 HTTP/gRPC 契约
- 无效工具调用的字段级纠正与恢复预算机制
- 人工输入与审批：持久化挂起问题并从宿主答复继续
- 分布式工具注册表：跨服务发布与发现能力，带租约路由

## 适用场景

- 在 Go 微服务中声明并生成 AI agent 与类型化工具
- 将既有 Go 服务方法通过 MCP 暴露给 agent 宿主
- 构建需要人工审批中断与恢复的持久化 agent 工作流

## 场景标签

`Agent 框架` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L21: Goa-AI extends Goa with AI agents, the Model Context Protocol
> L22: (MCP), and distributed tool registries. Write a design in Go; generate typed
> L40: |**An AI agent** that calls typed tools, returns structured answers, and can pause for human input|Agent quickstart

## 星数曲线

```mermaid
xychart-beta
    title "goadesign/goa-ai 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-16", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-04 15 → 2027-01-02 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `01caa868103a` · [字段定义](../../DATASET.md)*
