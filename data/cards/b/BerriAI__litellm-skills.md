# BerriAI/litellm-skills

⭐ 114 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/BerriAI/litellm-skills) · [官网](https://github.com/BerriAI/litellm-skills) · 组织维护

**管理 LiteLLM proxy 部署的 Agent 技能集**

面向 LiteLLM proxy 运维场景的 Agent Skills 集合，通过 curl 安装脚本部署后，供 agent 调用以管理运行中的部署：用户、团队、API key、组织、模型、MCP 服务器、AI agent 的增删改，以及用量查询和升级风险检查（只读，需 git 与 python3）。运行依赖已安装的 curl、运行中的 LiteLLM proxy 及 proxy admin key。MIT 许可。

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

- 覆盖 users/teams/keys/orgs/models/MCP servers/agents 的增删改技能
- view-usage 查询按用户/团队/组织/模型的日花费与 token 活动
- upgrade-risk 基于配置、流量、发布说明与迁移信息检查升级影响（只读）
- add-model 支持接入多种 LLM provider 并测试

## 适用场景

- 通过 agent 对话方式管理 LiteLLM proxy 的用户与预算
- 为部署注册与轮换模型凭证
- 评估版本升级或配置变更对现有部署的影响

## 场景标签

 · 领域:LLM 基础设施/运维

## 证据(README 行号)

> L3: Agent Skills for managing live LiteLLM proxy deployments. Requires `curl`.
> L74: - A running LiteLLM proxy

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/litellm-skills 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-05"]
    y-axis "stars" 99 --> 115
    line [104, 100, 104, 106, 107, 108, 109, 110, 111, 113, 114, 114]
```

2026-11-02 104 → 2026-12-05 114（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8a9b4c53c392` · [字段定义](../../DATASET.md)*
