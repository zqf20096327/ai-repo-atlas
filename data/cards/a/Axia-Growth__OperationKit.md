# Axia-Growth/OperationKit

⭐ 134 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Axia-Growth/OperationKit) · [官网](https://operationkit.com) · 组织维护

**面向 AI 实施顾问的自托管业务 agent 编排与知识库平台**

自托管的 agent 编排平台：将用户用自然语言描述的业务目标拆解为带验收标准的任务卡片，卡片在各自沙箱中运行编码 agent（默认 Claude Code），由独立 AI reviewer 按验收标准核验后交人工签收。内置客户端文件编译的知识库（带来源引用）、并行子卡编排、跨重启记忆、定时工作流、MCP 连接与加密密钥存储。每客户独立部署于其自有服务器，无共享云；Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务卡拆解→并行子卡→AI reviewer 核验→人工签收的工作流
- 客户端文件（Excel/CSV/PDF/Word 等）编译成带引用的知识库，纯 markdown 存储
- 自托管于客户自有服务器，无共享云与中央数据库
- MCP 连接与加密密钥存储，agent 按名使用密钥但不见其值

## 适用场景

- 顾问为客户搭建可自主运行的业务自动化任务板
- 将网站新线索自动录入 CRM 并起草跟进
- 按计划定时执行重复性业务流程并留有审核记录

## 场景标签

`Agent 框架` `编码 Agent` `工作流自动化` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L19: 3. **The harness owns the plumbing.** Each card runs a coding agent (Claude Code by default; Codex and
> L37: |**Breakdown and orchestration**|The Planning stage turns a stated outcome into a plan and acceptance criteria for 
> L41: |**Connections**|Link GitHub and Google Workspace once in Settings, add remote MCP servers, and store API keys in a

## 星数曲线

```mermaid
xychart-beta
    title "Axia-Growth/OperationKit 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 50 --> 141
    line [57, 69, 71, 78, 82, 87, 98, 100, 104, 107, 109, 115, 120, 125, 127, 129, 128, 130, 131, 132, 134, 134]
```

2026-11-19 57 → 2026-12-18 134（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `aa1c3b5c673d` · [字段定义](../../DATASET.md)*
