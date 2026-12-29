# naftiko/fleet

⭐ 14 · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/naftiko/fleet) · [官网](https://shipyard.naftiko.io/fleet/) · 组织维护

**企业将既有 API 治理为 agent 可用能力的平台**

Naftiko Fleet 是面向业务自动化的 agentic 能力平台，提出 Spec-Driven Integration，将既有 API 与数据封装为围绕 agent 任务组织、可治理的 capabilities。由三个可独立采用的组件组成：Crafter（VS Code 扩展，编辑 Ikanos 规范并用 Polychro lint）、Warden（Backstage 集成，负责目录、脚手架与交付）、Skipper（Kubernetes 集成，部署与运维）。底层 Ikanos 与 Polychro 为 Apache 2.0 开源；文档在 Naftiko Shipyard，另有免安装的 Playground 教程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个组件分别覆盖编写、治理、部署运维环节，可独立采用
- 基于 Ikanos 声明式 MCP 框架与 Polychro 规范 linter
- 提供 Playground 交互式教程（上下文工程、API 复用、编排三条路线）

## 适用场景

- 把公司现有 API 治理成供 agent 调用的能力目录
- 在 Kubernetes 上批量部署与运维 agent 能力
- 在 VS Code 中编写并校验能力规范

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Naftiko Fleet** is the agentic capability platform, for trusted business automation. It applies Spec-Driven Integr
> L11:  - Crafter is an **extension for VS Code** compatible IDEs to edit Ikanos specs and lint them with Polychro,
> L13:  - Skipper is a **Kubernetes integration** to deploy and operate a fleet of capabilities.

## 星数曲线

```mermaid
xychart-beta
    title "naftiko/fleet 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `aee6f2f98864` · [字段定义](../../DATASET.md)*
