# PromptPartner/agentsmith

⭐ 146 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/PromptPartner/agentsmith) · [官网](https://agentsmith.diy) · 组织维护

**给 AI agent 任务的验证护栏工具：让 agent 先出证明再完工**

围绕 Claude Code、Codex 等 coding agent 的开源 harness：安装后生成 AGENTS.md 规则与 .harness/verify.conf 检查配置，`agentsmith verify` 运行项目自身检查并记录回执，无人值守运行提供 maker/checker、沙箱、无网络、预算与尝试上限等约束；另含预提交密钥拦截、可选工具调用 guard、本地记忆搜索与配置审计。默认 lean 规则约 100 行，旧/小模型可用 --tier guided。面向将代码、文档、数据、研究等工作交给 AI agent 的用户。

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

- `agentsmith verify` 运行项目检查并为每项结果写回执
- 无人值守 maker/checker 运行：沙箱、无网络、预算与尝试上限
- 9 类工作 profile 定义不同任务的 done 标准
- 可选 --with-guard 工具调用 guard 拦截破坏性 Git 与密钥读取

## 适用场景

- 让 coding agent 改代码后自动跑检查并留存验证证据
- 无人值守 agent 任务加上范围、预算与人工合并的限制
- 按工作类型（运维、营销、研究等）为 agent 配置完成标准

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: # AgentSmith — the open-source agent harness
> L25: Your agent can do the work. AgentSmith makes it prove the result. It runs your project's own
> L43: AgentSmith, state December 2026: lean rules and your project's checks around Claude Code or Codex; understand and b

## 星数曲线

```mermaid
xychart-beta
    title "PromptPartner/agentsmith 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-12", "2026-12-24"]
    y-axis "stars" 143 --> 147
    line [144, 145, 146, 146]
```

2026-11-25 144 → 2026-12-24 146（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a3872a24a2da` · [字段定义](../../DATASET.md)*
