# mcheemaa/mistri

⭐ 20 · Ruby · MIT · 推送 2026-11-30 · [GitHub](https://github.com/mcheemaa/mistri) · [官网](https://mistri.sh) · 个人维护

**Ruby 应用的 agent 运行框架：持久会话与人工审批**

在 Ruby 应用内运行 AI agent 的 harness：提供持久化会话（memory/JSONL/Active Record/自定义 store）、流式事件输出、工具调用的人工审批与跨进程恢复、上下文压缩、结构化 JSON 输出、子代理委派以及 MCP 桥接（Streamable HTTP/stdio）。通过各厂商原生协议接入 Anthropic、OpenAI、Gemini，Gemfile 仅新增一行、零运行时 gem 依赖；支持 Ruby 3.2+，可与 Rails、Sinatra、Hanami 配合。当前为 pre-1.0，小版本可能包含契约变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持久会话：append-only 日志可跨进程、跨天恢复与审批
- 人工在环审批：工具调用可挂起，由其他进程记录决定后恢复
- Anthropic/OpenAI/Gemini 各自原生协议接入，不做最小公分母抽象
- MCP 桥接、子代理、上下文压缩、结构化输出，零运行时依赖

## 适用场景

- 在 Rails 应用中运行需要退款等敏感操作人工审批的 agent
- 需要崩溃后可恢复的长时间 agent 会话持久化
- 通过 MCP 接入外部工具并施加本地验证与审批边界

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  mistri , the agent harness for Ruby applications.
> L14: Mistri runs AI agents inside your own Ruby application, on your models, your
> L96: - **Three providers, no lowest common denominator.** Anthropic, OpenAI, and

## 星数曲线

```mermaid
xychart-beta
    title "mcheemaa/mistri 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-22 20 → 2026-12-21 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `20a3ac3764ad` · [字段定义](../../DATASET.md)*
