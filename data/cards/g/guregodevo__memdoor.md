# guregodevo/memdoor

⭐ 460 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/guregodevo/memdoor) · [官网](https://memdoor.ai) · 个人维护

**单二进制开源编码 agent，可接本地或云端模型跑工作流**

Go 编写的编码 agent 与工作流运行器：agent 可读取文件、编辑代码并运行检查；可重复任务通过 YAML 工作流编排，支持并行步骤、检查通过判定、审批门与失败断点续跑。通过 /connect 接入 OpenRouter、Anthropic、OpenAI 等提供商或本地运行时（memdoorllm、Ollama、llama.cpp、LM Studio、vLLM），无 key 模式可用本地开放权重模型。带 TUI 窗口、ACP 编辑器集成、GitHub Actions 内置工作流与 headless 脚本调用。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Go 二进制发行，提供 curl 安装脚本与 GitHub release 二进制
- YAML 工作流编排：并行步骤、检查通过判定、审批门、失败续跑
- /connect 支持多家云提供商与本地运行时（memdoorllm/Ollama/llama.cpp/LM Studio/vLLM），本地模式无 key
- 提供 ACP 协议编辑器集成（Zed/JetBrains 原生，VS Code 经扩展）

## 适用场景

- 在终端让 agent 读文件、改代码并跑测试
- 用 YAML 工作流做每晚自动处理 issue 并开 PR
- 在无 key 的机器上用本地开放权重模型运行编码 agent
- 在 GitHub Actions 中对 PR 做审查、补测试与失败分析

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: Memdoor is a coding agent and workflow runner. Give the agent a task to read
> L86: |`/connect`|Add a provider: OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Baseten, Groq, xAI, any OpenAI-compati
> L178: Local: `memdoor connect local` installs memdoorllm,

## 星数曲线

```mermaid
xychart-beta
    title "guregodevo/memdoor 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-23", "2026-12-26"]
    y-axis "stars" 418 --> 463
    line [421, 433, 435, 441, 447, 449, 450, 452, 453, 459, 460, 459, 460, 460]
```

2026-11-27 421 → 2026-12-26 460（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5aefc6fac875` · [字段定义](../../DATASET.md)*
