# PromptPartner/agentsmith

⭐ 146 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/PromptPartner/agentsmith) · [官网](https://agentsmith.diy) · 组织维护

**给 AI agent 工作加验证与凭证的规则框架**

AgentSmith 是围绕 Claude Code、Codex 等 coding agent 的开源 harness：为不同工作类型（软件开发、DevOps、营销、文档、数据、研究等 9 类工作档案）定义"完成"的判定标准，通过 `agentsmith verify` 运行项目自有检查并写入凭证（receipt）；无人值守运行时加入独立 checker、沙箱、无网络、预算与尝试上限。提供 lean/guided 两档规则，并内置对比评测机制测量规则的实际效果。提供 macOS/Windows/Linux 独立构建，内含运行时，无需 Python；也可由 agent 按官方安装指南代为安装。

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

- 9 类工作档案（software-dev、deep-research、security-audit 等）定义各自"done"的证明标准
- `agentsmith verify` 运行 .harness/verify.conf 检查并为每个结果写凭证
- lean/guided 双档规则：lean 约 100 行，`--tier guided` 面向更小或本地模型
- 有界无人值守 maker/checker 运行：沙箱、无网络、预算、尝试上限

## 适用场景

- 让 coding agent 交付代码前必须通过项目自有检查并留凭证
- 为无人值守的 agent 运行设置范围、预算与人工合并把关
- 为数据、文档、营销等非代码工作配置 agent 的完成标准与验证

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: # AgentSmith — the open-source agent harness
> L25: Your agent can do the work. AgentSmith makes it prove the result. It runs your project's own
> L43: AgentSmith, state December 2026: lean rules and your project's checks around Claude Code or Codex; understand and b

## 星数曲线

```mermaid
xychart-beta
    title "PromptPartner/agentsmith 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-12", "2026-12-26"]
    y-axis "stars" 143 --> 147
    line [144, 145, 146, 146]
```

2026-11-27 144 → 2026-12-26 146（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3f3a0737f035` · [字段定义](../../DATASET.md)*
