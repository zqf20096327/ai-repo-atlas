# boringstack-xyz/tsforge

⭐ 44 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/boringstack-xyz/tsforge) · [官网](https://tsforge.dev) · 组织维护

**TypeScript 全栈开发构建工具：指向仓库持续构建直至通过门禁**

面向全栈 TypeScript 应用的开发工具（harness）：指向现有仓库，持续执行构建直到设定的门禁通过，用于产出可靠、完整的现代 Web 应用。仓库为 monorepo 结构，包含 packages/core 核心包与 apps/docs 文档应用。文档托管在 tsforge.dev，提供 Quickstart 入口。采用 MIT 许可，技术栈涉及 Bun 与 TypeScript。README 信息有限，具体门禁机制与运行方式需查阅官方文档。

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

- 指向现有仓库自动执行构建流程
- 持续构建直到门禁（gate）通过
- monorepo 结构：packages/core 与 apps/docs
- 技术栈基于 Bun 与 TypeScript

## 适用场景

- 为 TypeScript 全栈项目设置自动化构建门禁
- 在现有仓库上运行持续构建直至验收通过

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13:  Ship full-stack TypeScript.
> L14:  Point it at your repo. Keeps building until the gate passes.

## 星数曲线

```mermaid
xychart-beta
    title "boringstack-xyz/tsforge 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-10", "2026-11-16", "2026-11-21", "2026-12-03", "2026-12-04"]
    y-axis "stars" 39 --> 45
    line [40, 41, 42, 43, 44, 44]
```

2026-11-01 40 → 2026-12-04 44（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-25 · 置信度 low · 依据 README sha `c5585f145a29` · [字段定义](../../DATASET.md)*
