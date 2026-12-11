# Generated-Computers/Locals

⭐ 857 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Generated-Computers/Locals) · [官网](https://generatedcomputers.com) · 组织维护

**面向 AI agent 的 Mac 本地推理服务器，支持多 agent 并发**

Locals 是运行在 Mac（Apple silicon）上的本地模型推理服务器，定位为 agent 而非普通聊天的服务端：为工具调用按各模型自身格式施加 GPU 上的语法约束，批量计算多路请求，在磁盘缓存长对话与系统提示以加速后续轮次，并内置重复调用检测、内存与挂起防护。提供 `locals code`/`launch`/`run`/`bench` 等命令，兼容 OpenAI、Anthropic、Ollama 协议。基于论文 Breaking the Space Barrier 的图路径校验方法。仅支持 macOS Apple silicon；部分模型需要 24 GB 内存。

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

- 为多 agent 并发编写的批量 GPU kernel，吞吐随并发请求数上升
- GPU 语法约束的工具调用输出，保证参数类型与 schema 一致
- 跨轮次/重启的对话与系统提示磁盘缓存
- 内置 agent 防护：重复调用中断、内存守卫、挂起释放

## 适用场景

- 在 Mac 上同时运行多个编码 agent（OpenCode、Cline、Aider 等）
- 为本地 agent 提供兼容 OpenAI/Anthropic/Ollama 协议的 API 端点
- 运行带严格 schema 约束的工具调用与 JSON 输出

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L7:  A local server made for agents rather than plain chat: tool calls, long
> L108: Locals runs AI models on your own Mac for agents, not for chatting with a raw
> L121: Locals is built on the paper

## 星数曲线

```mermaid
xychart-beta
    title "Generated-Computers/Locals 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 507 --> 888
    line [648, 650, 651, 540, 538, 687, 810, 824, 826, 829, 827, 828, 829, 845, 851, 856, 857, 857]
```

2026-11-12 648 → 2026-12-11 857（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2bbf8ebf35e5` · [字段定义](../../DATASET.md)*
