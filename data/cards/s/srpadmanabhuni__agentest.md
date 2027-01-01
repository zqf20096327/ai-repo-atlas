# srpadmanabhuni/agentest

⭐ 138 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/srpadmanabhuni/agentest) · [官网](https://srpadmanabhuni.github.io/agentest/) · 个人维护

**AI Agent 行为的离线确定性测试插件：从录制 trace 核验真实行为**

以 pytest 插件与 CLI 形式提供的 AI agent 评测框架：对录制的 OpenTelemetry GenAI trace、A2A AgentCard 与 MCP 工具清单运行规则化检查，覆盖无依据的成功声明、未授权工具调用、提示注入与 PII 泄露，全程离线、无 LLM judge、无需 API key，每次判定结果一致。内置 refill 与购物 agent 演示样例，提供 GitHub Action 在 CI 中作为门禁（检查失败即退出码 1）。需 Python 3.11+，pytest 需另行安装。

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

- 基于录制 trace 的规则化检查，无 LLM judge、无 API 成本
- 内置 demo 样例（refill 购药助手、购物 agent），无需克隆仓库即可体验
- 提供 LangGraph/LangChain、OpenAI Agents SDK、CrewAI、Google ADK 的录制与判定示例
- GitHub Action 一行接入 CI 门禁，并提供 MCP server 供编码 agent 检查 trace

## 适用场景

- 在 CI 中对 agent trace 做回归检测，拦截虚假的 "Done" 声明
- 检测 agent 的未授权工具调用与提示注入行为
- 审计 agent 回复中的 PII 泄露
- 对 LangGraph/CrewAI/OpenAI Agents SDK 等框架的运行记录做离线判定

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L36: agentest (agentest-ai on PyPI) is an open-source, offline, deterministic evaluation framework for AI agents. Built 
> L76: **Test what your agent did, not what it said.** agentest is an open-source (Apache-2.0) pytest plugin that checks w
> L199: Most agent evals I tried needed an LLM grader or a specific framework. I wanted something I could run in CI like a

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8a476300f430` · [字段定义](../../DATASET.md)*
