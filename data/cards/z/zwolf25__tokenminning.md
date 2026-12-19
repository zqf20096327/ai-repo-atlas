# zwolf25/tokenminning

⭐ 38 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/zwolf25/tokenminning) · [官网](https://medium.com/@zwolf25) · 个人维护

**给 AI 系统提升每 token 信息密度的上下文工程方法论与工具**

提出一套上下文工程方法论：通过按需检索、压缩冗余、结构化表达、升级阶梯（本地缓存→stub→按需读取）等原则与技术，降低常驻上下文并保留必要信息。附带可运行的 stdlib Python 工具（如 claude-md-lint、aiwork 本地任务存储，经 MCP 与 Claude 交互），含案例研究与技术指南，数据结果标注 measured/estimated/single run/illustrative 等证据等级。面向使用 Claude Code 等 coding agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 条上下文工程原则（按需检索、压缩、结构化、升级阶梯等）
- claude-md-lint 工具审计 CLAUDE.md 上下文栈，stdlib Python 只读运行，无需 API key
- aiwork 本地任务存储：经 MCP 暂存未完成工作并按需恢复
- 案例数据区分 measured/estimated/single run/illustrative 证据等级

## 适用场景

- 精简 Claude Code 的 CLAUDE.md 常驻上下文
- 为长会话设定上下文压缩阈值以控制成本
- 构建文档/RAG 流水线时按 token 预算设计检索与过滤

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Maximize intelligence per token
> L66: # Audit a demo CLAUDE.md stack (stdlib Python, read-only, never writes)
> L106: |**Trim Resident Context**|Remove always-loaded text that is injected elsewhere, duplicated, or rarely needed|CLAU

## 星数曲线

```mermaid
xychart-beta
    title "zwolf25/tokenminning 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-04", "2026-12-09", "2026-12-19"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-20 36 → 2026-12-19 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e1817832e622` · [字段定义](../../DATASET.md)*
