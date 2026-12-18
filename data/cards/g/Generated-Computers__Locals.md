# Generated-Computers/Locals

⭐ 882 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Generated-Computers/Locals) · [官网](https://generatedcomputers.com) · 组织维护

**面向 AI agent 的 Mac 本地推理服务器**

在 Mac（Apple silicon）上本地运行模型的服务器，定位是给 coding agent 用而非普通聊天：批量并发请求、GPU 上的语法约束工具调用、对话 KV 状态落盘以加速续轮、防重复/防挂起的 agent 守卫、`locals run` 多 agent 分工执行。兼容 OpenAI、Anthropic、Ollama 三类 API，可对接 OpenCode、Cline、Aider、OpenHands、Claude Code 等工具。基于一篇关于图约束推理的论文实现，宣称内存占用与批处理吞吐相对 mlx-lm 有差异。通过安装脚本或 PyPI 安装，仅支持 macOS Apple silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并发批处理推理，GPU kernel 针对多请求同时计算
- GPU 语法约束的工具调用输出，保证按 schema 解析
- 对话与长 system prompt 落盘，重启后续轮加速
- 兼容 OpenAI / Anthropic / Ollama API 及多种 coding agent

## 适用场景

- 在本机为多个并行 coding agent 提供模型服务
- 给 OpenCode/Cline/Aider 等工具接本地模型
- 在 Mac 上离线运行 agent 工作流，数据不出本机

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7:  A local server made for agents rather than plain chat: tool calls, long
> L108: Locals runs AI models on your own Mac for agents, not for chatting with a raw
> L121: Locals is built on the paper

## 星数曲线

```mermaid
xychart-beta
    title "Generated-Computers/Locals 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 504 --> 916
    line [651, 540, 538, 687, 810, 824, 826, 829, 827, 828, 829, 845, 851, 856, 857, 858, 859, 864, 870, 871, 874, 882]
```

2026-11-19 651 → 2026-12-18 882（+231）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `fbf054b8bce4` · [字段定义](../../DATASET.md)*
