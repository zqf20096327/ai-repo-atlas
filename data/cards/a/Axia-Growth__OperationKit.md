# Axia-Growth/OperationKit

⭐ 140 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Axia-Growth/OperationKit) · [官网](https://operationkit.com) · 组织维护

**面向 AI 实施顾问的自托管业务 agent 编排工具**

为在客户业务内部署运行 AI agent 提供的基础设施：通过卡片陈述业务目标，规划阶段生成可审批的分解计划，每张卡片在独立沙箱内运行编码 agent（默认 Claude Code，亦支持 Codex/Grok），由独立 AI 审查者按验收标准核验结果。内置知识库编译（Excel/PDF/Word 等文件转链接笔记）、跨重启记忆、定时工作流、MCP 连接与加密密钥存储。定位为按客户自托管、无集中云的部署模式，供顾问向客户安装与交付。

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

- 卡片式任务分解：规划器生成带验收标准的计划，大任务拆分并行子卡片
- 独立 AI 审查者按标准核验每张完成的卡片，代码变更经 CI 后以 PR 交付
- 客户文件（Excel/CSV/PDF/Word/聊天记录）编译为带引用的知识库，纯 markdown 存储
- 工作区多租户隔离、加密密钥存储、远程 MCP 服务器连接

## 适用场景

- 作为 AI 实施顾问为客户内部署一套自托管的 agent 工作系统
- 将网站新线索自动写入 CRM 并起草跟进内容等业务流程自动化
- 用聊天机器人把大型任务交给看板并行执行并由人签收

## 场景标签

`Agent 框架` `工作流自动化` `聊天机器人` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L19: 3. **The harness owns the plumbing.** Each card runs a coding agent (Claude Code by default; Codex and
> L41: |**Connections**|Link GitHub and Google Workspace once in Settings, add remote MCP servers, and store API keys in a
> L131: |Agent / HTTP / MCP API reference|docs/api/README.md|

## 星数曲线

```mermaid
xychart-beta
    title "Axia-Growth/OperationKit 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 113 --> 142
    line [115, 120, 125, 127, 129, 128, 130, 131, 132, 134, 135, 137, 138, 140, 140]
```

2026-12-02 115 → 2026-12-31 140（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f1ef9fc412d5` · [字段定义](../../DATASET.md)*
