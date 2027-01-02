# srpadmanabhuni/agentest

⭐ 141 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/srpadmanabhuni/agentest) · [官网](https://srpadmanabhuni.github.io/agentest/) · 个人维护

**给 AI Agent 开发者的离线确定性测试框架（pytest 插件）**

以 pytest 插件形式提供的 Agent 测试工具：读取记录的 agent 追踪（OpenTelemetry GenAI、A2A AgentCard、MCP 工具列表），运行基于规则的检查，检测虚报成功的"Done"声明、未授权工具调用、提示注入与 PII 泄露，每项检查返回 pass/fail/n/a 及证据。离线运行、无需 LLM 评审、无 API key、结果确定可复现；支持 CI 门禁（提供 GitHub Action）、浏览器版 playground 及 Hugging Face 上的检查清单数据集。需 Python 3.11+，pytest 需另行安装。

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

- 基于规则的离线检查：虚报成功、未授权工具调用、提示注入、PII 泄露
- 无需 LLM 评审，输出确定可复现，适合 CI 门禁
- 支持从 LangGraph/LangChain、OpenAI Agents SDK、CrewAI、Google ADK 的记录导入
- 提供 pytest 插件、CLI（agentest std/demo/import）与 MCP server

## 适用场景

- 在 CI 中对 agent 追踪跑确定性检查并阻断回归
- 检测 agent 虚报"Done"或未经授权调用工具
- 测试 LangGraph/CrewAI/OpenAI Agents SDK 等框架编写的 agent

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L36: agentest (agentest-ai on PyPI) is an open-source, offline, deterministic evaluation framework for AI agents. Built 
> L76: **Test what your agent did, not what it said.** agentest is an open-source (Apache-2.0) pytest plugin that checks w
> L95: Install (Python 3.11 or newer). pytest then loads the agentest plugin by itself; there is nothing to enable. pytest

## 星数曲线

```mermaid
xychart-beta
    title "srpadmanabhuni/agentest 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-19", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 151
    line [5, 14, 15, 137, 138, 138]
```

2026-11-15 5 → 2027-01-02 138（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ef3722cf31aa` · [字段定义](../../DATASET.md)*
