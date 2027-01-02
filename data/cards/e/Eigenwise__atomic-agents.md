# Eigenwise/atomic-agents

⭐ 6,385 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Eigenwise/atomic-agents) · [官网](https://eigenwise.github.io/atomic-agents/) · 个人维护

**组件化构建 AI Agent 的 Python 框架：模型读写、代码决策**

Python Agent 框架，将 Agent 组织为输入输出明确的可组合单元（agent 与 tool 接口一致），由用户自己的代码控制流程分支，支持流式对话、动态上下文提供者、多轮历史管理。模型输出通过 Instructor 约束到 Pydantic schema，不符 schema 时自动重试至多 3 次。附 Atomic Forge 预置工具库（复制进项目使用），支持 OpenTelemetry 可观测性（Grafana/Langfuse/Phoenix）。需 Python 3.12+，pip 安装，模型访问需 provider API key。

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

- Agent 与工具同为输入输出明确的 Python 组件，可互换组合
- 基于 Instructor 的 schema 约束输出，失败自动重试
- 动态上下文提供者每次调用读取数据库/文件/时钟
- Atomic Forge 预置工具复制进项目后归用户所有

## 适用场景

- 用 Python 代码编排多步骤 LLM 工作流
- 构建文档问答、深度研究、客服台等示例类应用
- 接入 Grafana/Langfuse/Phoenix 监控 Agent 行为
- 在 Claude Code/Cursor 等编程助手中获得框架使用技能

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: In Atomic Agents, an agent is a normal piece of Python: one thing in, one thing out. You snap the pieces together, a
> L91: Atomic Agents talks to models through Instructor, which gets the model to fill in your class. The agents and tools 
> L93: So Anthropic, Gemini, Groq, Mistral, Ollama and everything that speaks the OpenAI API work too. Install the provide

## 星数曲线

```mermaid
xychart-beta
    title "Eigenwise/atomic-agents 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6350 --> 6388
    line [6353, 6354, 6353, 6356, 6357, 6361, 6363, 6365, 6364, 6368, 6370, 6372, 6374, 6375, 6378, 6379, 6380, 6385, 6385]
```

2026-12-04 6,353 → 2027-01-02 6,385（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `45133f5b9502` · [字段定义](../../DATASET.md)*
