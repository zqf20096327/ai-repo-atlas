# ahwurm/localharness

⭐ 87 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ahwurm/localharness) · [官网](https://localharness.dev) · 个人维护

**面向本地 LLM 的开源自托管 agent 运行框架**

LocalHarness 是一个自托管的 agent harness，通过 OpenAI 兼容 API 连接用户本地运行的模型（也可代为启动模型服务器），用 YAML 定义 agent，配备工具、MCP 服务器、权限门与各自独立上下文的辅助 agent。核心为小型 agent 循环，记忆、手机端、Discord、图像生成、自改进循环与无头浏览器均为可一键启停的插件。需要 Python 3.12+ 与 uv，事件流与日志留在本地，声明不收集遥测，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 vLLM、llama.cpp、Ollama、LM Studio 四种本地运行时，统一经 OpenAI 兼容客户端接入
- 每个工具调用前置权限门，读入不可信内容的 agent 不被授予改动本机的工具
- agent 以 YAML 定义，支持元任务流水线（计划+分步+critic）
- Claude Code 插件布局的插件可安装并生成适配报告

## 适用场景

- 在自己机器上用本地模型运行编程与研究 agent
- 无遥测、无账号的本地 agent 会话与日志管理
- 通过手机页面或 Discord 远程驱动本地 agent

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L9: LocalHarness is an open-source, self-hosted agent harness for local LLMs. It connects to a model you serve over an O
> L44: Agents are YAML. A project's agents live in its `.localharness/agents/` and yours in `~/.localharness/agents/`, the

## 星数曲线

```mermaid
xychart-beta
    title "ahwurm/localharness 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17"]
    y-axis "stars" 73 --> 88
    line [74, 75, 76, 77, 79, 80, 82, 83, 84, 86, 87, 87]
```

2026-11-18 74 → 2026-12-17 87（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d4d84dfd0a68` · [字段定义](../../DATASET.md)*
