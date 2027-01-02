# guregodevo/memdoor

⭐ 461 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/guregodevo/memdoor) · [官网](https://memdoor.ai) · 个人维护

**终端里的开源编码 agent 与工作流运行器，支持本地模型**

以单个 Go 二进制分发的编码 agent 与工作流运行器：agent 可读文件、编辑代码、运行检查；工作流用 YAML 定义步骤图，支持并行执行、检查通过判定、审批门、失败续跑、CI 与 cron 触发。接入方式包括 OpenRouter、Anthropic、OpenAI 等云提供商的 key，或通过 memdoorllm/Ollama/llama.cpp 等本地运行时免 key 运行。附带决策模型降低 token 消耗，内置十多个 GitHub Actions 工作流，提供 TUI、编辑器（ACP 协议）与脚本三种使用形态。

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

- YAML 工作流：并行步骤、检查通过判定、审批门、失败续跑
- /connect 支持云提供商与本地运行时（Ollama/llama.cpp/LM Studio/vLLM）免 key 运行
- 内置 pr-triage、pr-review、security-review 等 GitHub Actions 工作流
- 通过 ACP 协议被 Zed、JetBrains 原生托管，VS Code 经扩展接入

## 适用场景

- 让 agent 修失败测试、审 diff、写测试并跑检查
- 夜间 cron 自动处理仓库 issue 并开 PR
- 在无 key 的本地机器上用开源权重模型跑编码任务
- 在 CI 中对 pull request 做验证式审查

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L24: Memdoor is a coding agent and workflow runner. Give the agent a task to read
> L85: |`/connect`|Add a provider: OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Baseten, Groq, xAI, any OpenAI-compati
> L26: checked steps, parallel tasks and approval gates. Run it with a local model or

## 星数曲线

```mermaid
xychart-beta
    title "guregodevo/memdoor 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-23", "2026-12-27", "2027-01-02"]
    y-axis "stars" 446 --> 462
    line [447, 449, 450, 452, 453, 459, 460, 459, 460, 461, 461]
```

2026-12-04 447 → 2027-01-02 461（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a99aef477d39` · [字段定义](../../DATASET.md)*
