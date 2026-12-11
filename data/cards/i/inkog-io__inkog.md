# inkog-io/inkog

⭐ 33 · Go · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/inkog-io/inkog) · [官网](https://inkog.io) · 组织维护

**AI Agent 代码的静态安全扫描器：上线前查注入与失控**

面向 AI Agent 代码的静态分析工具，检测 LLM 控制终止条件的 token 消耗循环、递归工具调用、prompt injection 汇点、缺少人工审批的破坏性工具调用、跨租户状态泄漏与 MCP 工具投毒等模式，覆盖 21 个框架（Python/TS/无代码）。发现项映射到 EU AI Act 第 14/15 条、NIST AI RMF、ISO 42001 与 OWASP LLM Top 10。通过 npx、brew、go install 使用 CLI，或以 MCP server 形式接入编辑器，支持 GitHub Actions 与 SARIF 上报。注意：仓库内 CLI 开源，但分析依赖托管引擎，目前仅对 beta 合作方开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 静态扫描 Agent 特有风险：token bombing、递归工具调用、prompt injection 汇点、缺少人工审批
- 发现项映射到 EU AI Act 第 14/15 条、NIST AI RMF、ISO 42001、OWASP LLM Top 10
- 支持 21 个框架（LangChain/CrewAI/AutoGen/Dify/n8n 等）及 MCP server 审计
- 提供五种扫描策略预设与 SARIF 报告、HTML 深度扫描报告

## 适用场景

- 在 CI 中扫描 Agent 仓库并上传 SARIF 到 GitHub Security tab
- 对部署中的 Agent 端点做 prompt injection 与越狱探测
- 生成 EU AI Act 合规报告
- 审计 SKILL.md 包与 MCP server 描述

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Static analysis that catches the bugs only agent code can have — token bombing, prompt injection, missing oversight
> L95: **Code-first:** LangChain · LangGraph · CrewAI · AutoGen · AG2 · OpenAI Agents · Semantic Kernel · Azure AI Foundry

## 星数曲线

```mermaid
xychart-beta
    title "inkog-io/inkog 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-12 31 → 2026-12-11 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5563a2458fb0` · [字段定义](../../DATASET.md)*
