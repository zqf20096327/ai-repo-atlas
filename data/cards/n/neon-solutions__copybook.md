# neon-solutions/copybook

⭐ 76 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/neon-solutions/copybook) · [官网](https://copybook.dev) · 组织维护

**供开发团队定义、测试与追踪用户复制的代码片段和 agent 提示词**

面向开发者工具团队的提示词与代码片段管理工具：将散落在组件中的复制粘贴内容（多语言连接片段、模型页示例、'粘贴到 coding agent' 的提示词）定义为带类型与版本的条目，提供 list/snapshot/check/test/eval/usages/report/studio 等 CLI 子命令；snapshot 做渲染快照并可在 CI 中检测过期，test 解析、类型检查并运行片段，eval 将提示词交给 coding agent 或经 Gauge 在 Docker 中按标准评判每次运行。以 @copybook/core（零依赖定义与渲染）与 @copybook/cli 两个包发布，另提供 shadcn registry 组件。处于 0.x，小版本可能含破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 片段与提示词的类型化、版本化定义（@copybook/core 零依赖）
- snapshot/check 快照测试：CI 中检测过期渲染结果
- eval 子命令经 Gauge 在 Docker 中按标准评判提示词运行
- shadcn registry 组件：agent prompts、code variants、command tabs

## 适用场景

- 追踪产品文档里各页面展示了哪些片段与提示词
- 在 CI 中保证代码示例仍然可运行
- 对提示词做版本变更报告并评审渲染前后差异

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L7: Define, test, and track the code snippets and agent prompts your users copy. Docs and examples are at copybook.dev.
> L20: Copybook answers these by making every snippet, command, and prompt a typed, versioned definition:
> L34: |`@copybook/cli`|`list`, `snapshot`, `check`, `test`, `eval`, `usages`, `report`, and `studio`. `eval --engine gaug

## 星数曲线

```mermaid
xychart-beta
    title "neon-solutions/copybook 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-20", "2026-12-25"]
    y-axis "stars" 56 --> 77
    line [57, 62, 65, 66, 67, 68, 69, 70, 73, 74, 75, 76, 76]
```

2026-11-26 57 → 2026-12-25 76（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2437d0249c10` · [字段定义](../../DATASET.md)*
