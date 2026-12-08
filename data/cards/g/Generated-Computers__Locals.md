# Generated-Computers/Locals

⭐ 851 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Generated-Computers/Locals) · [官网](https://generatedcomputers.com) · 组织维护

**面向 AI agent 的 Mac 本地模型推理服务器**

在 Mac（Apple silicon）本地运行 AI 模型的推理服务器，面向 agent 场景而非普通聊天：支持工具调用的语法约束解码、多请求并行计算的 GPU 内核、会话与长 system prompt 的磁盘缓存跨回合复用、循环工具调用与内存溢出的防护。兼容 OpenCode、Cline、Aider、OpenHands、Claude Code 等 coding agent，以及任何 OpenAI、Anthropic 或 Ollama 协议的应用。通过安装脚本或 uv/PyPI 安装，首次运行自动下载适配 Mac 的模型。基于一篇关于图约束推理的论文实现。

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

- 为多 agent 并行设计的批量 GPU 内核与请求调度
- GPU 上应用语法约束的工具调用生成，保证 JSON/schema 解析
- 会话与长 prompt 跨重启的磁盘缓存
- 提供 locals code/launch/run/bench 等面向 agent 工具的命令

## 适用场景

- 在 Mac 本地同时运行多个 coding agent
- 为 OpenCode、Cline、Aider 等工具接入本地模型后端
- 需要工具调用输出严格符合 schema 的 agent 工作流

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7:  A local server made for agents rather than plain chat: tool calls, long
> L98: Locals runs AI models on your own Mac for agents, not for chatting with a raw
> L111: Locals is built on the paper

## 星数曲线

```mermaid
xychart-beta
    title "Generated-Computers/Locals 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 507 --> 882
    line [644, 646, 647, 648, 650, 651, 540, 538, 687, 810, 824, 826, 829, 827, 828, 829, 845, 851, 851]
```

2026-11-08 644 → 2026-12-08 851（+207）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8c8dd8d94403` · [字段定义](../../DATASET.md)*
