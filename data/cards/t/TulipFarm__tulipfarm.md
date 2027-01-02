# TulipFarm/tulipfarm

⭐ 29 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/TulipFarm/tulipfarm) · [官网](https://tulipfarm.ai) · 组织维护

**自托管 agent 工作台：让 AI 代理处理团队表格与工作流并审批变更**

自托管的 agent harness，提供团队共享工作区：表格（Tables）、文件与知识、任务、工作流、技能等概念组织业务运营；给代理配置指令、模型、技能与允许的操作，代理提出变更后经人工审批（Inbox/审查卡）才生效，任务以 TUL-xxx 键跟踪 queued/working/waiting for a person/done/failed 等状态。通过 Docker、npm 或源码运行，含 351 个应用的 MCP 连接目录与 Slack、Google Workspace、GitHub 等连接；自托管版无官方支持，暂无付费方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 代理提出变更、人工审批后生效的 human-in-the-loop 机制
- 字段规则（格式校验）与审批（业务判断）双重检查
- 含 351 个应用的 MCP 连接目录，可运行 Claude Code/Codex/Copilot CLI 等编码代理
- Soul 提供 Git 支持的表格与代理定义历史

## 适用场景

- 让销售助理代理起草线索跟进并经审批写入表格
- 把带审批步骤的流程固化为可触发的工作流
- 从 Slack 或 Google Workspace 里调用团队代理

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Agent harness for one person unicorns**
> L5: **Build and run your business operations with AI and agents in a shared workspace for your team. Run AI agents on yo
> L84: 3. **Create the agent.** Give it a name, instructions, a model, any **Skills** it needs and its allowed actions. Sa

## 星数曲线

```mermaid
xychart-beta
    title "TulipFarm/tulipfarm 星数(近 11 点)"
    x-axis ["2026-10-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 12 --> 30
    line [13, 14, 17, 20, 23, 25, 26, 27, 28, 29, 29]
```

2026-10-18 13 → 2027-01-02 29（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d4d5e5f03e8b` · [字段定义](../../DATASET.md)*
