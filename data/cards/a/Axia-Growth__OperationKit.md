# Axia-Growth/OperationKit

⭐ 140 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Axia-Growth/OperationKit) · [官网](https://operationkit.com) · 组织维护

**自托管 AI 任务编排台：顾问为客户部署并管理 agent 工作**

面向 AI 实施顾问的自托管 harness：客户以自然语言提出目标，规划器生成带验收标准的计划，人工批准后由沙箱中的编码 agent（默认 Claude Code，亦支持 Codex 与 Grok）执行，独立 AI reviewer 按标准核验结果。内置客户知识库（Excel/PDF/Word 等编译为带引用的 markdown 笔记）、并行子卡片、定时 Workflows、加密密钥库与 GitHub/Google Workspace 连接。每客户独立安装于自有服务器，无共享云。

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

- 自然语言目标 → 计划审批 → 子卡片并行执行的编排循环
- 独立 AI reviewer 按验收标准核验每张完成的卡片
- 客户知识库自动按卡片分发上下文，答案带来源引用
- 模型无关：知识库与历史为纯文件，可切换 AI 供应商

## 适用场景

- 为每个客户在其自有服务器上部署一套 agent 工作台
- 把官网新线索写入 CRM 并起草跟进邮件等业务流程自动化
- 通过聊天机器人派发任务并在 Needs you 处理人工决策
- 用 Workflows 定时运行周报、数据整理等重复工作

## 场景标签

`Agent 框架` `编码 Agent` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L9: babysitting sessions. Operation Kit is a capable harness that does that work so you don't have to.
> L19: 3. **The harness owns the plumbing.** Each card runs a coding agent (Claude Code by default; Codex and
> L41: |**Connections**|Link GitHub and Google Workspace once in Settings, add remote MCP servers, and store API keys in a

## 星数曲线

```mermaid
xychart-beta
    title "Axia-Growth/OperationKit 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 118 --> 142
    line [120, 125, 127, 129, 128, 130, 131, 132, 134, 135, 137, 138, 140, 140]
```

2026-12-03 120 → 2027-01-01 140（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `404aaa5c0133` · [字段定义](../../DATASET.md)*
