# guregodevo/memdoor

⭐ 461 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/guregodevo/memdoor) · [官网](https://memdoor.ai) · 个人维护

**单 Go 二进制的开源编码 agent，支持本地与云端模型**

Memdoor 是一个编码 agent 与工作流运行器：agent 可读取文件、编辑代码并运行检查；可重复任务由 YAML 工作流编排，含并行步骤、检查通过才算完成、带 diff 的审批门与失败续跑。决策模型按校准概率过滤读取以降低 token 消耗。通过 ACP 接入 Zed、JetBrains、VS Code，支持终端 TUI、手机远程链接、MCP 服务器、GitHub Actions 内置工作流（pr-review、pr-triage 等）。本地可用 memdoorllm/Ollama/llama.cpp/LM Studio/vLLM，无 key；云端走 OpenRouter 或各厂商 key。Apache 2.0。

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

- YAML 工作流：并行步骤、审批门、失败从失败步骤续跑
- 决策模型过滤读取，配对运行显示输入 token 下降 74%
- 本地运行时 memdoorllm（MLX/CUDA），或连接 Ollama/llama.cpp/LM Studio/vLLM
- 经 Agent Client Protocol 被 Zed 与 JetBrains 原生托管

## 适用场景

- 在终端用本地开源权重模型完成代码修改与测试
- 用 cron 每晚自动处理一个 open issue 并开 PR
- 在 GitHub Actions 里对 PR 做分诊与审查
- 通过 SSH 网关在远程机器上运行编码任务

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L24: Memdoor is a coding agent and workflow runner. Give the agent a task to read
> L85: |`/connect`|Add a provider: OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Baseten, Groq, xAI, any OpenAI-compati

## 星数曲线

```mermaid
xychart-beta
    title "guregodevo/memdoor 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 431 --> 463
    line [433, 435, 441, 447, 449, 450, 452, 453, 459, 460, 459, 460, 461, 461]
```

2026-11-29 433 → 2026-12-28 461（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f0e10dc10945` · [字段定义](../../DATASET.md)*
