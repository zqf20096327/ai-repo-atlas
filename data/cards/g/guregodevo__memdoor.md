# guregodevo/memdoor

⭐ 460 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/guregodevo/memdoor) · [官网](https://memdoor.ai) · 个人维护

**开发者终端里的开源编码 agent 与工作流运行器，Go 单二进制**

Memdoor 是一个 Go 编写的编码 agent 与工作流运行器：agent 端负责读取文件、编辑代码、运行检查；工作流以 YAML 定义步骤，支持并行执行、审批门、失败恢复、定时任务与 CI 触发。通过 /connect 接入 OpenRouter、厂商 API、OpenAI 兼容端点或本地运行时（memdoorllm/Ollama/llama.cpp/LM Studio/vLLM），无 key 也可用本地模型。附带 ACP 编辑器接入、GitHub Actions 内置工作流、远程手机查看与 MCP 服务器加载。限制：`:free` 模型宿主会用输入数据做训练。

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

- YAML 工作流：并行步骤、检查通过才算完成、审批门与失败步恢复
- /connect 接入多家 provider 及本地运行时，无 key 可用本地模型
- GitHub Actions 内置 13+ 工作流（pr-review、security-review、team-solve 等）
- ACP 协议接入 Zed/JetBrains/VS Code，支持 MCP 服务器

## 适用场景

- 让 agent 读代码、改代码并跑测试直到检查通过
- 用 YAML 工作流编排可重复的多步开发任务
- 定时跑 cron 自动处理 open issue 并提 PR
- 在 GitHub Actions 里做 PR 审查与安全审查

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L23: Memdoor is a coding agent and workflow runner. Give the agent a task to read
> L24: files, edit code and run checks. For repeatable work, a workflow coordinates
> L85: |`/connect`|Add a provider: OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Baseten, Groq, xAI, any OpenAI-compati

## 星数曲线

```mermaid
xychart-beta
    title "guregodevo/memdoor 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-23", "2026-12-24"]
    y-axis "stars" 416 --> 464
    line [420, 421, 433, 435, 441, 447, 449, 450, 452, 453, 459, 460, 459, 460, 460]
```

2026-11-25 420 → 2026-12-24 460（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bf3fbec444b0` · [字段定义](../../DATASET.md)*
