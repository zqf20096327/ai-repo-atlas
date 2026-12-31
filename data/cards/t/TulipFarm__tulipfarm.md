# TulipFarm/tulipfarm

⭐ 29 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/TulipFarm/tulipfarm) · [官网](https://tulipfarm.ai) · 组织维护

**给团队提供共享工作区，用 AI 代理运行业务流程并保留人工审批**

一个可自托管的团队工作区，将业务记录（Tables）、任务（Tasks）、文件知识、代理（Agents）与审批流程组织在一起：为每个代理配置指令、模型、技能与允许的动作，代理对记录提出的修改需经人工批准后生效，任务运行状态包括 queued/working/waiting for a person 等。工作流可配置触发器与审批步骤。提供 curl 安装脚本、npm CLI、源码运行与 Cloud 版；自托管版无官方支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 代理修改记录前经人工审批（review card 展示具体行变更）
- 字段规则校验格式、审批流程校验业务判断的双重检查机制
- 含 351 个带官方 MCP 服务器的应用目录及 Slack/Google Workspace/GitHub 连接
- Soul 提供 Git 备份的表与代理定义版本历史

## 适用场景

- 让销售代理起草跟进内容，审批后写入 Leads 表
- 按资格指南自动审核线索并提议状态变更
- 将审批环节固化为可重复的业务工作流

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Build and run your business operations with AI and agents in a shared workspace for your team. Run AI agents on yo
> L82: 3. **Create the agent.** Give it a name, instructions, a model, any **Skills** it needs and its allowed actions. Sa
> L98: |**Agents vs Bud**|**Agents** are saved assistants with their own instructions, model, skills and allowed actions. 

## 星数曲线

```mermaid
xychart-beta
    title "TulipFarm/tulipfarm 星数(近 11 点)"
    x-axis ["2026-10-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 30
    line [13, 14, 17, 20, 23, 25, 26, 27, 28, 29, 29]
```

2026-10-18 13 → 2026-12-31 29（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ca1279bfe963` · [字段定义](../../DATASET.md)*
