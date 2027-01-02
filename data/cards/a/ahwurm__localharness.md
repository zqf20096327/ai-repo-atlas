# ahwurm/localharness

⭐ 99 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ahwurm/localharness) · [官网](https://localharness.dev) · 个人维护

**本地 LLM 的开源编码 agent harness（自托管）**

面向本地模型的 agent harness：通过 OpenAI 兼容 API 连接用户自服务的模型（vLLM、llama.cpp、Ollama、LM Studio）或代为启动模型，以 YAML 定义带工具、MCP 服务器与权限门控的 agent。核心 agentic 循环精简，记忆、手机端、Discord、图像生成、无头浏览器等以插件形式一键启停。会话与日志全部存于本地磁盘，无账号、零遥测，MIT 许可。需 Python 3.12+ 与 uv。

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

- 连接 vLLM/llama.cpp/Ollama/LM Studio 四种运行时，统一走 OpenAI 兼容客户端
- 每个工具调用前置权限门控，读不可信内容的 agent 不获变更性工具
- 零遥测：会话与日志存本地，支持 --private 会话不留任何记录
- 兼容 Claude Code 插件布局，可安装其插件并生成适配报告

## 适用场景

- 在自有机器上跑编码/研究 agent，数据不出本地
- 为自建 harness 起步提供事件流、日志与性能数据参考
- 替代闭源 agent harness 以获得成本优化与本地控制

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: LocalHarness is an open-source, self-hosted agent harness for local LLMs. It connects to a model you serve over an O
> L50: Point it at vLLM, llama.cpp, Ollama or LM Studio; the agents, tools, permission gate and plugins are the same on al

## 星数曲线

```mermaid
xychart-beta
    title "ahwurm/localharness 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 79 --> 99
    line [80, 82, 83, 84, 86, 87, 89, 91, 93, 94, 96, 97, 98, 98]
```

2026-12-04 80 → 2027-01-02 98（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8579cada0228` · [字段定义](../../DATASET.md)*
