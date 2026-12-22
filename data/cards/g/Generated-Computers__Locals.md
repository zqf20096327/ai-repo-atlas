# Generated-Computers/Locals

⭐ 921 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Generated-Computers/Locals) · [官网](https://generatedcomputers.com) · 组织维护

**面向 agent 场景的 Mac 本地模型推理服务器，支持多 agent 并行**

Locals 是运行在 Apple silicon Mac 上的本地推理服务器，针对 agent 负载而非聊天交互设计：多个请求批量并行计算、按各模型自身工具调用格式在 GPU 上施加语法约束、跨轮次保留会话与长系统提示、自带重复/挂起/OOM 守卫。兼容 OpenAI、Anthropic、Ollama 三种 API 的应用，可与 OpenCode、Cline、Aider、Claude Code 等编码 agent 配合，并提供 `locals run` 多 agent 分工执行。基于图约束的论文方法将格式检查内存降至约 3 MB。仅支持 macOS on Apple silicon。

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

- 多 agent 请求批量并行，GPU kernel 针对多请求编写
- GPU 上的语法约束保证工具调用始终可解析
- 会话与系统提示跨重启持久化，增量读取
- `locals code`/`locals launch`/`locals run` 一命令接入各 agent 工具

## 适用场景

- 在 Mac 上同时运行多个编码 agent（OpenCode/Cline/Aider 等）
- 为依赖 OpenAI/Anthropic/Ollama API 的本地应用提供推理后端
- 长提示、多轮工具调用的 agent 任务加速

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L7:  A local server made for agents rather than plain chat: tool calls, long
> L116: Locals runs AI models on your own Mac for agents, not for chatting with a raw
> L121: the way it computes a batch of requests on your Mac's graphics chip to the way
> L129: Locals is built on the paper

## 星数曲线

```mermaid
xychart-beta
    title "Generated-Computers/Locals 星数(近 22 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 664 --> 944
    line [687, 810, 824, 826, 829, 827, 828, 829, 845, 851, 856, 857, 858, 859, 864, 870, 871, 874, 882, 890, 921, 921]
```

2026-11-23 687 → 2026-12-22 921（+234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `03cd8bb5988d` · [字段定义](../../DATASET.md)*
