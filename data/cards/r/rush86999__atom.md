# rush86999/atom

⭐ 913 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/rush86999/atom) · 个人维护

**给企业自托管搭建带治理机制的 AI Agent 平台**

开源、自托管的 AI Agent 平台，部署模型为单租户本地工作区，含用户、角色与工作区边界。核心机制：将业务规则、字段映射与上下文作为可复用「教学」保存给 Agent；执行路径内置权限、策略检查、人工审批检查点与审计记录；支持持久化等待与重启后恢复任务。示例流程包括报价生成、发票核对、工作簿编辑等，可生成 Word/PowerPoint 文档。需 Python 3.11–3.13、Node.js 20.9+ 与 npm，通过 git clone 与 make 命令运行，入门样例无需模型或云密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 权限、策略检查与人工审批检查点内置于执行路径
- 业务规则与纠正可作为可复用教学快照保存
- 持久化任务支持等待、重启后恢复与未决需求阻断
- BYOK 模型路由，支持本地 OpenAI 兼容端点

## 适用场景

- 为报价、发票核对等业务流程搭建可审查的 AI Agent
- 在自托管环境中保留人工审批与审计记录
- 将字段映射与商业术语沉淀为可复用的 Agent 教学

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Atom — Open-source AI agents with built-in governance
> L17: Atom helps you build AI agents around the way your team works: the files they
> L107: an industry restriction. The broader project covers **multi-agent orchestration,
> L108: durable workflows, agent memory, human oversight, BYOK model and cost routing,

## 星数曲线

```mermaid
xychart-beta
    title "rush86999/atom 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-12-02", "2026-12-04"]
    y-axis "stars" 908 --> 916
    line [910, 909, 911, 915, 914, 915, 914, 913, 912, 913, 913]
```

2026-11-01 910 → 2026-12-04 913（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `62e3a28ddc61` · [字段定义](../../DATASET.md)*
