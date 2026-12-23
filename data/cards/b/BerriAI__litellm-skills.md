# BerriAI/litellm-skills

⭐ 118 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/BerriAI/litellm-skills) · [官网](https://github.com/BerriAI/litellm-skills) · 组织维护

**通过 Agent Skill 管理在线 LiteLLM 代理部署的运维技能集**

面向 LiteLLM 代理管理员的一组 Agent Skills，覆盖用户、团队、API key、组织、模型、MCP 服务器、Agent 的增删改，以及用量查询和升级风险检查。每个技能对应一项运维操作，升级技能会比对 release notes 与当前配置并输出手动步骤，写入单独的配置副本。运行依赖 curl、一个已运行的 LiteLLM 代理和管理员 key，升级技能还需 git 与 python3。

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

- 覆盖 users/teams/keys/orgs/models/MCP/agents 七类资源的增删改技能
- view-usage 按用户/团队/组织/模型查询每日花费与 token 活动
- upgrade-risk 检查迁移影响并生成手动步骤，仅写入独立配置副本

## 适用场景

- 运维 LiteLLM 代理时让 agent 代为创建用户、团队和 key
- 为代理接入新的 LLM 提供商并测试连通性
- 版本升级前评估配置、数据库与流量的迁移风险

## 场景标签

 · 领域:LLM 基础设施/运维管理

## 证据(README 行号)

> L3: Agent Skills for managing live LiteLLM proxy deployments. Requires `curl`.
> L43: |`add-model`|Add any LLM provider (OpenAI, Azure, Anthropic, Bedrock, Ollama…) and test it.|
> L74: - A running LiteLLM proxy

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/litellm-skills 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 109 --> 119
    line [110, 111, 113, 114, 115, 114, 115, 116, 118, 118]
```

2026-11-24 110 → 2026-12-23 118（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `eb2d998fd4cd` · [字段定义](../../DATASET.md)*
