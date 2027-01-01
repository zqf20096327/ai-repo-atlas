# srpadmanabhuni/agentest

⭐ 138 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/srpadmanabhuni/agentest) · [官网](https://srpadmanabhuni.github.io/agentest/) · 个人维护

**AI Agent 行为的离线确定性测试框架：从记录轨迹核验真实行为**

开源（Apache-2.0）pytest 插件形式的 AI agent 评测框架：读取 OpenTelemetry GenAI 轨迹、A2A AgentCard 与 MCP 工具清单，运行规则检查，覆盖未实现却声称成功的回答、未授权工具调用、提示注入与 PII 泄露。完全离线、无需 API key、无 LLM judge，检查结果确定性可复现，可在 CI 中以退出码作门槛。内置示例轨迹可直接运行 demo，提供 GitHub Action 与 MCP server，支持从 LangGraph/LangChain、OpenAI Agents SDK、CrewAI、Google ADK 等框架导入已记录的运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则检查不依赖 LLM judge 与 API key，结果确定性
- 捕获未earned成功声明、未授权工具调用、提示注入、PII 泄露
- 内置示例轨迹，agentest demo 命令离线演示 FAIL/PASS
- 提供 pytest 插件、GitHub Action 与 MCP server 集成

## 适用场景

- 在 CI 中对 agent 轨迹做回归门槛检查
- 核查 agent 是否真的执行了它声称完成的操作
- 检测 agent 轨迹中的提示注入与 PII 泄露
- 离线评测 LangGraph/CrewAI/OpenAI SDK 等框架记录的运行

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21: agentest (agentest-ai on PyPI) is an open-source, offline, deterministic evaluation framework for AI agents. Built 
> L61: **Test what your agent did, not what it said.** agentest is an open-source (Apache-2.0) pytest plugin that checks w
> L184: Most agent evals I tried needed an LLM grader or a specific framework. I wanted something I could run in CI like a

## 星数曲线

```mermaid
xychart-beta
    title "srpadmanabhuni/agentest 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-19", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 151
    line [5, 14, 15, 137, 138, 138]
```

2026-11-15 5 → 2027-01-01 138（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `a68124515382` · [字段定义](../../DATASET.md)*
