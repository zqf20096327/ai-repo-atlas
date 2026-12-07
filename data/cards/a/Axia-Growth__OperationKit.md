# Axia-Growth/OperationKit

⭐ 129 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Axia-Growth/OperationKit) · [官网](https://operationkit.com) · 组织维护

**给 AI 实施顾问的自托管 agent 工作台：把业务任务交给编排 harness**

面向 AI 实施顾问的自托管 harness：顾问以自然语言在卡片上陈述业务目标，planner 读取客户知识库生成带验收标准的计划，人工批准后由沙箱中的编码 agent（默认 Claude Code）执行，独立的 AI reviewer 按标准复核，人工签收。内置知识库（Excel/PDF/Word 等编译为带出处的 markdown 笔记）、卡片并行拆分、跨重启记忆、定时 Workflows、GitHub/Google Workspace 连接与加密密钥库。每客户独立部署在其自有服务器，无共享云。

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

- 三步工作循环：陈述目标→批准计划→harness 执行与复核
- 每张卡片在独立沙箱运行编码 agent，独立 AI reviewer 对照验收标准评分
- 客户文件（Excel/CSV/PDF/Word/聊天记录）编译为带出处的 markdown 知识库
- 每客户一个独立安装，数据与 AI 账号归客户所有，模型可切换

## 适用场景

- 为每个客户在其服务器上部署一套 AI 工作环境
- 把'新线索进 CRM 并起草跟进'这类业务目标交给 agent 执行
- 用 Workflows 定时跑重复性业务流程
- 让多个团队在同一安装里用 Workspaces 分区协作

## 场景标签

`Agent 框架` `知识库管理` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L19: 3. **The harness owns the plumbing.** Each card runs a coding agent (Claude Code by default; Codex and
> L41: |**Connections**|Link GitHub and Google Workspace once in Settings, add remote MCP servers, and store API keys in a
> L124: |Agent / HTTP / MCP API reference|docs/api/README.md|

## 星数曲线

```mermaid
xychart-beta
    title "Axia-Growth/OperationKit 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 33 --> 137
    line [41, 57, 69, 71, 78, 82, 87, 98, 100, 104, 107, 109, 115, 120, 125, 127, 129, 129]
```

2026-11-18 41 → 2026-12-07 129（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `02aee8796c85` · [字段定义](../../DATASET.md)*
