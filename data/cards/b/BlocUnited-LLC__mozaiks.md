# BlocUnited-LLC/mozaiks

⭐ 25 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/BlocUnited-LLC/mozaiks) · 组织维护

**自托管运行时：以 YAML+轻量代码定义并运行多租户 AI 应用**

Mozaiks 是一个自托管的 AI 应用工厂运行时，将 Studio（应用创建与管理界面）、基于 AG2 的 AI 工作流编排（规划、工具调用、人工审核、生成）以及带严格校验的生成应用文件（模块、页面、工作流、配置、品牌资产）组合在一起。应用生命周期分为 Genesis Build（首次完整构建）与 Refinement Run（增量变更），产物需通过类型化契约校验后才能激活。运行时内置订阅/权益门控、端口与适配器架构、多租户隔离，生成的应用为 provider-neutral 且可自托管，不依赖 BlocUnited 托管平台。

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

- 由 AG2 驱动的 AI 工作流编排：规划、工具使用、人工审核与生成
- Genesis Build / Refinement Run 生命周期与生成产物的严格契约校验
- 运行时内建订阅计划到功能权益的门控（entitlement gate）与租户隔离
- 端口/适配器架构：Entitlement、ArtifactStore、Backend、Sandbox 均可替换

## 适用场景

- 以 YAML 定义并以 AI 辅助迭代开发多租户 SaaS 应用
- 自托管运行带认证、计费与实时 UI 的 AI 原生产品
- 为应用添加可校验、可回溯的 AI 工作流与模块

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: Mozaiks is an open-source AI app factory for building, running, and iterating on
> L23: - **AI workflow orchestration powered by AG2** for planning, tool use, human
> L286: Generated apps are provider-neutral and self-hostable: a Dockerfile, a compose

## 星数曲线

```mermaid
xychart-beta
    title "BlocUnited-LLC/mozaiks 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-20", "2026-12-26"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-27 24 → 2026-12-26 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `fe9f759b43be` · [字段定义](../../DATASET.md)*
