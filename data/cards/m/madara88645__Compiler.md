# madara88645/Compiler

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/madara88645/Compiler) · [官网](https://prcompiler.com/) · 个人维护

**把模糊需求编译为结构化提示词与可检验工作流的开发者工具**

面向 AI agent 使用者的提示词工程工具：将粗略请求整理为 Prompt/Context/Skill 三层 brief，编译为可审查的提示词、系统指令与执行计划；配套 Agent Lab 记录并对比带/不带上下文与技能时的回复，用成功检查项（含排除与人工核验标记）评分，支持 token 估算、基准对比、PR 安全审查与 MCP/agent 文件导出。可用 Rules only 无模型离线运行，也可连接 25 家提供商、ChatGPT 计划或本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层 brief（Prompt/Context/Skill）编译为提示词、系统指令与计划
- Agent Lab 按 4 类短语检查项对比有无上下文/技能的回复效果
- 连接方式：25 家提供商 API、ChatGPT 计划、Ollama/LM Studio 本地模型
- Rules only 模式无需 API key，附 CLI 工具 prcompiler

## 适用场景

- 测试项目上下文与技能文件对 agent 回答质量的实际影响
- 把会议记录整理为决策与待确认问题的结构化 brief
- 审查 pull request 是否符合既定任务与验收标准

## 场景标签

`提示工程` `工作流自动化` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Find out which instructions actually help your agent.** Write the task once. Test it with and without project cont
> L51: |Turn a rough request into a reviewable brief|Compiler|Compiled prompt|

## 星数曲线

```mermaid
xychart-beta
    title "madara88645/Compiler 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-25 29 → 2026-12-24 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cb1fcaa24a42` · [字段定义](../../DATASET.md)*
