# syrokomskyi/forge

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/syrokomskyi/forge) · [官网](https://warpgogol.com) · 个人维护

**为 AI 辅助开发提供仓库内治理机制与 CLI 的平台**

Forge 是面向 AI 辅助软件开发的治理平台，以 monorepo 形式组织：核心包提供运行时、CLI 与插件 SDK，另有 TypeScript 栈、Astro 栈、独立仓库提取和多产品协调等插件。机制包括项目契约、RFC/ADR 流程、agent skills、命名规范与 spec vendoring，合并到 main 的变更通过确定性验证门而非仅凭 agent 自述完成确认。包经 npm trusted publishing（OIDC）独立发版，仓库自托管，要求 Node.js 24+，v10 与 v9 不向后兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 RFC/ADR 工作流、项目契约与命名规范等治理机制
- 核心包含运行时、CLI 与插件 SDK，另有 4 个栈/协调插件
- 合并前经确定性验证门校验变更
- 通过 npm trusted publishing（OIDC）独立版本发布

## 适用场景

- 为 AI agent 参与的仓库建立合并验证门
- 用 RFC/ADR 流程管理 AI 辅助开发的技术决策
- 多产品仓库间的协调治理

## 场景标签

 · 领域:软件开发工具/工程方法

## 证据(README 行号)

> L3: **Repository-native governance for AI-assisted software development** — project contracts, RFCs, ADRs, agent skills,
> L9: |`packages/forge`|`@warpgogol/forge`|core runtime, CLI, plugin SDK|

## 星数曲线

```mermaid
xychart-beta
    title "syrokomskyi/forge 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 12 --> 17
    line [13, 15, 16, 15, 15]
```

2026-12-23 13 → 2026-12-27 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fbada55a76ee` · [字段定义](../../DATASET.md)*
