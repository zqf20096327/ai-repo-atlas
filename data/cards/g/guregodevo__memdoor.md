# guregodevo/memdoor

⭐ 449 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/guregodevo/memdoor) · [官网](https://memdoor.ai) · 个人维护

**终端里的开源 coding agent：单 Go 二进制，支持本地模型与工作流**

Memdoor 是一个以单个 Go 二进制分发的 coding agent 与工作流运行器：agent 可读取文件、编辑代码并运行检查；重复性工作通过 YAML 工作流协调，支持并行步骤、检查通过判定、审批门与失败续跑。可接入 OpenRouter、Anthropic 等云厂商，或通过 `memdoor connect local` 运行本地模型（自带 memdoorllm 运行时，兼容 Ollama/llama.cpp/LM Studio/vLLM）。内置决策模型以减少输入 token，提供 ACP 编辑器集成、headless 脚本模式、GitHub Actions 内置工作流与端到端加密的手机远程查看。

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

- 单 Go 二进制，支持 curl 脚本安装、GitHub release 与源码构建
- YAML 工作流：并行步骤、审批门、失败续跑、本地 cron 定时
- 决策模型按回合筛选工具与读取，README 报告输入 token 减少 74%
- 通过 ACP 协议在 Zed/JetBrains/VS Code 中宿主运行

## 适用场景

- 在终端用本地开源权重模型读写代码并跑测试
- 夜间定时让 agent 处理一个 backlog issue 并提 PR
- 在 GitHub Actions 中做 PR 审查、安全审查与测试生成
- 在编辑器内通过 ACP 使用 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: Memdoor is a coding agent and workflow runner. Give the agent a task to read
> L26: checked steps, parallel tasks and approval gates. Run it with a local model or
> L86: |`/connect`|Add a provider: OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Baseten, Groq, xAI, any OpenAI-compati

## 星数曲线

```mermaid
xychart-beta
    title "guregodevo/memdoor 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 0 --> 493
    line [191, 4, 381, 387, 389, 391, 394, 398, 406, 408, 409, 410, 415, 417, 418, 420, 421, 433, 435, 441, 447, 449]
```

2026-11-02 191 → 2026-12-05 449（+258）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bc063a25ab82` · [字段定义](../../DATASET.md)*
