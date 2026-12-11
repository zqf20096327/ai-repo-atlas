# tallclub/matimo

⭐ 25 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/tallclub/matimo) · [官网](http://matimo.dev/) · 组织维护

**为 AI agent 工具调用提供策略治理与审批的层**

Matimo 是位于 AI agent 与工具之间的治理层：用一份 YAML 定义工具，即可从 Python、TypeScript、LangChain、CrewAI 或 MCP 调用。策略引擎按低/中/高/危急四级对每次调用分类风险，应用确定性安全规则，在需要时发起人工审批，并写入哈希链审计日志。内置 15 个元工具让 agent 在人工与策略管控下自建工具；含 10 个 provider 包共 129 个工具及 449 个 Composio 目录工具（仅 TypeScript）。MIT 许可，由公司维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一份 YAML 工具定义跨 Python/TypeScript/LangChain/CrewAI/MCP 使用
- 风险四级分类、9 条内容规则、HMAC 签名审批与哈希链审计日志
- 15 个元工具实现受控的 agent 自建工具流程（draft→人工批准→使用）
- 10 个 provider 包共 129 个工具，另有 449 个 Composio 目录工具（仅 TS）

## 适用场景

- 给调用外部 API、数据库、邮件、shell 的 agent 加风险闸门与审计
- 团队在多个 agent 框架间复用同一套工具定义与策略
- 让 agent 在运行时自建工具但不静默执行不可信代码
- 高风险操作（如 DELETE、shell 命令）强制人工审批

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L22: Matimo is a governance layer for the tools AI agents call. Define a tool once in YAML; run it from Python, TypeScri
> L107:  The agent calls matimo.execute; the policy gate checks it (approval handler, content validator, risk classifier, 
> L150: Every integration goes through the same policy engine, so a rule you set once applies everywhere.

## 星数曲线

```mermaid
xychart-beta
    title "tallclub/matimo 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-09 25 → 2026-12-11 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `41a289ad4bb8` · [字段定义](../../DATASET.md)*
