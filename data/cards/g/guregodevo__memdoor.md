# guregodevo/memdoor

⭐ 461 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/guregodevo/memdoor) · [官网](https://memdoor.ai) · 个人维护

**开源命令行编码代理：本地或云端模型执行读写码与工作流**

Memdoor 是一个用 Go 编写、以单一二进制分发的编码代理与工作流运行器：代理可读取文件、编辑代码并运行检查；工作流以 YAML 定义步骤图，支持并行执行、检查通过判定、审批门、失败续跑，并可由手动、CI 或本地 cron 触发。模型接入支持 OpenRouter、Anthropic、OpenAI 等服务商 API key，或通过 memdoorllm/Ollama/llama.cpp/LM Studio 连接本地模型。内置十余个 GitHub Actions 工作流（PR 审查、测试编写、issue 分诊等），并提供 TUI、编辑器集成（ACP 协议）与脚本化 headless 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 工作流：并行步骤、检查判定、审批门、失败续跑
- 决策模型过滤读取以降低输入 token 消耗
- 本地模型路径：memdoorllm（MLX/CUDA）或 Ollama/llama.cpp/LM Studio
- 内置 14 个 GitHub Actions 工作流（pr-review、write-tests 等）

## 适用场景

- 在终端让代理读代码、改代码、跑测试
- 用 YAML 工作流编排可复现的多步骤编码任务
- 在 GitHub Actions 中做 PR 审查与 issue 分诊
- 无 API key 时用本地开源模型运行编码代理

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L24: Memdoor is a coding agent and workflow runner. Give the agent a task to read
> L26: checked steps, parallel tasks and approval gates. Run it with a local model or
> L85: |`/connect`|Add a provider: OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Baseten, Groq, xAI, any OpenAI-compati

## 星数曲线

```mermaid
xychart-beta
    title "guregodevo/memdoor 星数(近 13 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-23", "2026-12-27", "2026-12-30"]
    y-axis "stars" 433 --> 463
    line [435, 441, 447, 449, 450, 452, 453, 459, 460, 459, 460, 461, 461]
```

2026-12-01 435 → 2026-12-30 461（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bf83784d4b84` · [字段定义](../../DATASET.md)*
