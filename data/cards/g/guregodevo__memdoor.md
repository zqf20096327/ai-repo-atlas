# guregodevo/memdoor

⭐ 452 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/guregodevo/memdoor) · [官网](https://memdoor.ai) · 个人维护

**为开发者在终端提供编码代理与可复现工作流执行**

以单个 Go 二进制发布的终端编码代理：Agent 负责读文件、改代码、跑检查；工作流以 YAML 编排，支持并行步骤、审批门、失败恢复、CI 与 cron 触发。内置决策模型按回合过滤工具与读取以减少 token 消耗。可接入 OpenRouter、Anthropic、OpenAI 等多家供应商，或通过 memdoorllm/Ollama 等在本地跑开源权重模型，无需 API key。提供 TUI 窗口、编辑器集成（ACP 协议）、脚本模式与 GitHub Actions 工作流。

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

- 单 Go 二进制的终端编码代理（TUI）
- YAML 工作流：并行步骤、审批门、失败步恢复、cron 定时
- 决策模型按回合裁剪工具与读取，实测减少 74% 输入 token（README 数据）
- 支持本地模型（memdoorllm/Ollama/llama.cpp/LM Studio/vLLM），无需 key

## 适用场景

- 让代理读取、修改代码并通过测试检查
- 把代码评审、PR 分诊、修测试等流程固化为可复用工作流
- 在 GitHub Actions 中自动评审 PR 或生成测试
- 无 API key 时在本地机器跑开源模型完成编码任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L23: Memdoor is a coding agent and workflow runner. Give the agent a task to read
> L85: |`/connect`|Add a provider: OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Baseten, Groq, xAI, any OpenAI-compati
> L177: Local: `memdoor connect local` installs memdoorllm,

## 星数曲线

```mermaid
xychart-beta
    title "guregodevo/memdoor 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 374 --> 459
    line [381, 387, 389, 391, 394, 398, 406, 408, 409, 410, 415, 417, 418, 420, 421, 433, 435, 441, 447, 449, 450, 452, 452]
```

2026-11-08 381 → 2026-12-08 452（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ed7bc99a22b3` · [字段定义](../../DATASET.md)*
