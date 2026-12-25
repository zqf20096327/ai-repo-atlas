# BlocUnited-LLC/mozaiks

⭐ 25 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/BlocUnited-LLC/mozaiks) · 组织维护

**自托管 AI 应用工厂：以 YAML 定义多租户 AI 应用**

自托管运行时与生成框架，用于构建、运行 AI 原生多租户 Web 应用，运行时内置实时 UI、认证、订阅计费与功能门控。应用以 YAML 契约与 Python/JS 存根定义，经严格类型模型校验后激活。核心机制：Genesis Build 生成首个完整应用，后续变更经 Refinement Run 增量重建；AI 工作流编排基于 AG2。需 Python 3.11+、Node.js 20.19+/22.12+、MongoDB。面向希望快速搭建并迭代 AI 产品的开发者。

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

- 以 YAML 契约定义模块、工作流、页面，激活前严格校验
- Genesis Build / Refinement Run 的应用生命周期管理
- 内置订阅-权益-功能门控运行时原语
- 端口适配器架构（Entitlement/ArtifactStore/Sandbox 等）可替换

## 适用场景

- 快速搭建带计费与认证的多租户 SaaS 应用
- 在本地 Studio 中迭代生成和修改 AI 应用
- 自托管部署 AI 驱动的 Web 产品

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: Mozaiks is an open-source AI app factory for building, running, and iterating on
> L22: - **Mozaiks Studio** for creating apps, continuing builds, and managing them.
> L23: - **AI workflow orchestration powered by AG2** for planning, tool use, human

## 星数曲线

```mermaid
xychart-beta
    title "BlocUnited-LLC/mozaiks 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-20", "2026-12-25"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-26 24 → 2026-12-25 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `2a97e397331c` · [字段定义](../../DATASET.md)*
