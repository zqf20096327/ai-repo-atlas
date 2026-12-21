# kolega-ai/kolega-code

⭐ 22 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/kolega-ai/kolega-code) · [官网](https://kolega-ai.github.io/kolega-code/) · 组织维护

**终端编码 agent：模型自写多 agent 编排程序**

本地优先的终端编码 agent。其 Gigacode 引擎让模型针对大型任务编写 Python 编排程序，由运行时执行：支持并行阶段、流水线、对抗性验证、评审面板等组合，运行时强制并发上限与 token 预算；每次 agent 调用写入磁盘日志，未变更的调用在恢复时零成本重放。默认关闭，可用普通模式做计划/构建、仓库工具、终端执行、Web 搜索、MCP 接入，并经 ACP 协议由 Zed/VS Code 驱动。安装依赖 Python 3.11.5+，需 API key、ChatGPT 登录或本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gigacode：模型编写 Python 编排程序，运行时执行并落盘日志，可跨会话恢复
- 内容键控的恢复机制：未变更调用重放零 token 成本，脚本改动后仍有效
- 按角色路由模型：主循环/工具调用/思考分别配置，工作流内可 model_override
- MCP（streamable_http/sse/stdio）接入与 Zed/VS Code 的 ACP 集成

## 适用场景

- 在终端里对整个仓库做审查、迁移或多工作流任务
- 把大任务拆成并行子 agent 并控制 token 预算
- 通过一次性 ask 命令在脚本或 CI 中调用 agent
- 在 Zed 或 VS Code 中驱动完整 agent 会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: Kolega Code is a local-first terminal coding agent. For work that is too broad
> L13: for one agent loop, its **Gigacode** engine has the model write a Python program

## 星数曲线

```mermaid
xychart-beta
    title "kolega-ai/kolega-code 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-22 22 → 2026-12-21 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fa89a33bf9f3` · [字段定义](../../DATASET.md)*
