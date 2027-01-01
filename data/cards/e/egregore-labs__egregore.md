# egregore-labs/egregore

⭐ 292 · Shell · MIT · 推送 2026-11-07 · [GitHub](https://github.com/egregore-labs/egregore) · [官网](https://egregore.xyz/) · 组织维护

**给团队与其 AI 编码 agent 的共享组织记忆层**

在 Claude Code、Codex、Pi、Prime Agent 四种 agent 之间提供共享组织记忆：决策、发现与交接以 Markdown 形式存放在独立 Git 仓库中，链接进工作区的 memory/ 目录，支持本地关键词与语义搜索，让 agent 检索并引用来源记录。内置 handoff、reflect、ask 等工作流命令，通过 npx create-egregore 安装并创建实例。运行时开源（MIT），本地记忆与搜索可离线运行；另提供可选托管服务 Egregore Connect；默认开启可关闭的本地遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨四种 agent（Claude Code/Codex/Pi/Prime Agent）的共享记忆仓库
- 记忆以 Markdown 存于独立 Git 仓库，保留历史
- 本地关键词与语义搜索，agent 可引用来源记录
- handoff/reflect/quest 等 10 个团队协作工作流

## 适用场景

- 团队成员在不同 AI agent 间接力未完成的工作
- 沉淀并追溯团队的设计决策及其理由
- 让新人通过共享记忆了解组织的工作惯例

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: Egregore gives people and their AI agents a shared organizational memory.
> L98: The open-source runtime includes memory, local search, coordination workflows,

## 星数曲线

```mermaid
xychart-beta
    title "egregore-labs/egregore 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 290 --> 295
    line [294, 293, 292, 291, 292, 292]
```

2026-12-03 294 → 2027-01-01 292（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-22 · 置信度 high · 依据 README sha `5f856146b6d4` · [字段定义](../../DATASET.md)*
