# naftiko/fleet-capability-platform

⭐ 14 · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/naftiko/fleet-capability-platform) · [官网](https://shipyard.naftiko.io/fleet/) · 组织维护

**将既有 API 治理为 agent 能力的平台**

Naftiko Fleet 是面向企业自动化自动化的 agentic capability 平台，采用 Spec-Driven Integration 将现有 API 与数据转化为围绕 agent 任务构建的受治理 capabilities。由三个可独立使用的组件组成：Crafter（VS Code 兼容 IDE 扩展，编辑 Ikanos 规格并用 Polychro 做规格检查）、Warden（Backstage 集成，负责编目、脚手架与交付）、Skipper（Kubernetes 集成，部署与运维 capabilities）。底层依赖完全开源（Apache 2.0）的 Ikanos 与 Polychro，并提供在线 Playground 与三条引导式教程轨道，完整文档在 Naftiko Shipyard 站点。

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

- 三个组件可独立采用：Crafter（IDE 扩展）、Warden（Backstage 集成）、Skipper（Kubernetes 集成）
- 基于开源的 Ikanos 声明式 MCP 框架与 Polychro 规格 linter
- 提供在线 Playground 与三条引导式教程轨道，无需安装即可体验
- Spec-Driven Integration 覆盖从编写到规模化运维治理的完整流程

## 适用场景

- 将企业已有 API 封装为受治理的 agent 可用能力
- 在 Kubernetes 上部署与运维一组 capabilities
- 在 IDE 中编写并检查 Ikanos 规格文件
- 通过 Backstage 对 capabilities 做编目与交付管理

## 场景标签

 · 领域:AI 基础设施/agent 能力治理

## 证据(README 行号)

> L3: **Naftiko Fleet** is the agentic capability platform, for trusted business automation. It applies Spec-Driven Integr
> L9: The Naftiko Fleet delivers Spec-Driven Integration **end to end**, from authoring a capability to operating and gove
> L11:  - Crafter is an **extension for VS Code** compatible IDEs to edit Ikanos specs and lint them with Polychro,
> L13:  - Skipper is a **Kubernetes integration** to deploy and operate a fleet of capabilities.

## 星数曲线

```mermaid
xychart-beta
    title "naftiko/fleet-capability-platform 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-30 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3b2bf9caab29` · [字段定义](../../DATASET.md)*
