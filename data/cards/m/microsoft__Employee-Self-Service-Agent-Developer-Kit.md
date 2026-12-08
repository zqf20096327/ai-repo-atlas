# microsoft/Employee-Self-Service-Agent-Developer-Kit

⭐ 33 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/microsoft/Employee-Self-Service-Agent-Developer-Kit) · 组织维护

**定制 Microsoft ESS 员工自助 agent 的开发者工具包**

基于 Microsoft Copilot Studio 的员工自助（ESS）agent 的方案、示例与工具 monorepo：在 VS Code 中通过 GitHub Copilot Chat 运行 /setup、/planner 等技能，将员工场景转化为落地计划（系统连接、任务依赖、角色与负责人），并协调定制 agent。定位为示例/学习工具而非受支持的 Microsoft 产品。安装脚本一键装齐 VS Code、Python 3.12、Git、gh CLI、.NET 运行时等依赖；编辑器内定制体验需要 GitHub Copilot 订阅。ess-flightcheck 部分为计划中未交付。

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

- 一条命令安装全部开发环境（Windows PowerShell / macOS bash 脚本）
- /planner 在 agent 环境存在前即可生成 rollout 计划，草稿本地保存
- /roles 进行 rollout 角色登记（不授予 Entra/Power Platform 权限）
- 提供 VS Code 火箭图标的图形化引导视图与 Copilot Chat 命令两种使用方式

## 适用场景

- 规划企业 ESS agent 的分阶段上线方案与职责分工
- 在 VS Code 中用 Copilot 定制员工自助 agent
- 校验 ESS 部署的许可、身份与集成配置就绪状态

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A monorepo of solutions, samples, and tooling for the Microsoft Employee Self-Service (ESS) agent built on Microsoft
> L51: |`solutions/ess-maker-skills/`|Plan ESS rollouts, coordinate owners, and customize your agent using GitHub Copilot 

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Employee-Self-Service-Agent-Developer-Kit 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-15", "2026-12-02", "2026-12-08"]
    y-axis "stars" 28 --> 34
    line [30, 29, 31, 32, 33, 33]
```

2026-11-07 30 → 2026-12-08 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `65e60c78b260` · [字段定义](../../DATASET.md)*
