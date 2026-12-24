# pymc-labs/daimon

⭐ 26 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pymc-labs/daimon) · [官网](https://daimon.pymc-labs.com/) · 组织维护

**企业级 agent 工作流治理层：工具权限、独立审批与可验证运行记录**

定位为企业 agent 工作流的治理层：定义 agent 可调用的工具权限，对变更要求独立双人审批（禁止自批、发起人不能审批），并以 CLI 校验每次运行记录的完整性。支持 Microsoft Teams、Slack、Discord 与定时任务作为入口，开发者可从 Claude Code、Codex 等 MCP 客户端调用其 agent。用户自行运维 Daimon 与 Postgres，仓库提供 Azure Container Apps 模板，本地可通过 Docker Compose 快速启动，支持 test mode 跳过真实写入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具权限管控与工作区/频道级访问检查
- 双人独立审批机制：禁自批、发起人不可审批、每人计一次
- CLI 校验运行记录完整性（daimon workflows verify）
- test mode 将审批发给测试者并跳过真实写入

## 适用场景

- 数据科学/贝叶斯计算结果发布前需双人审批
- 多团队共享工作流时按权限隔离各自可见的记录
- 上线前用合成记录验证各受众的数据访问边界
- 自托管企业 agent 平台的运行留痕与审计

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L11: **The governance layer for enterprise agent workflows**
> L48: You operate Daimon and Postgres. Requests can enter through Microsoft Teams, Slack, Discord or a schedule. Develope
> L58: Start with the local quickstart using Docker Compose, a model provider and a Discord server you control. For a team

## 星数曲线

```mermaid
xychart-beta
    title "pymc-labs/daimon 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-18", "2026-12-24"]
    y-axis "stars" 25 --> 28
    line [26, 27, 26, 26]
```

2026-11-25 26 → 2026-12-24 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `304d40ede85a` · [字段定义](../../DATASET.md)*
