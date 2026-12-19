# Generated-Computers/Locals

⭐ 882 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Generated-Computers/Locals) · [官网](https://generatedcomputers.com) · 组织维护

**为多 agent 并发设计的 Mac 本地模型推理服务器**

面向 coding agent 而非聊天场景的本地推理服务器：在 Apple silicon Mac 上运行 AI 模型，支持多个 agent 同时请求的批量计算、GPU 上的语法约束工具调用、跨轮次会话与长系统提示的磁盘持久化、循环调用与内存守护。兼容 OpenAI/Anthropic/Ollama API 的应用，一条命令接入 OpenCode、Cline、Aider 等编码助手。基于论文 Breaking the Space Barrier 的图路径格式校验机制，宣称约 3MB 即可表达一个格式约束。仅支持 macOS on Apple silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并发批处理：为少量并发请求编写的 GPU kernel
- GPU 上应用语法的工具调用生成，保证按 schema 解析
- 会话状态落盘，重启后长对话续读
- locals code/launch/run 提供 agent 工具接入与任务拆分

## 适用场景

- 在 Mac 上同时跑多个编码 agent 而不串行排队
- 给 OpenCode/Cline/Aider 等工具接本地模型后端
- 长上下文、工具调用密集的本地 agent 任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7:  A local server made for agents rather than plain chat: tool calls, long
> L108: Locals runs AI models on your own Mac for agents, not for chatting with a raw
> L112: teams of agents split one task between them. Locals is built for this work, from

## 星数曲线

```mermaid
xychart-beta
    title "Generated-Computers/Locals 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 504 --> 916
    line [540, 538, 687, 810, 824, 826, 829, 827, 828, 829, 845, 851, 856, 857, 858, 859, 864, 870, 871, 874, 882, 882]
```

2026-11-20 540 → 2026-12-19 882（+342）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2a482cabc77c` · [字段定义](../../DATASET.md)*
