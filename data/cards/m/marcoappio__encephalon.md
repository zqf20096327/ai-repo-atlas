# marcoappio/encephalon

⭐ 94 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/marcoappio/encephalon) · [官网](https://github.com/isaachinman/encephalon) · 组织维护

**为编码 agent 提供仓库内持久化、可 Git 合并的知识记录库**

以 Git 可合并的 JSON 记录形式存储编码 agent 所需的仓库级知识（决策、架构、约定、工作流等），并用一次性 SQLite 全文索引提供 CLI 与同步 JavaScript API 检索。init 在 AGENTS.md/CLAUDE.md 写入托管块引导 agent 使用已装技能；记录为 append-only，通过 supersedes 表示变更；支持多分支并行写入后的冲突头校验。无账号、无遥测、无嵌入、无后台进程、无运行时网络访问，需 Node.js ≥24.22.1，npm 安装于仓库根。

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

- 知识记录以 JSON 随 Git 存储可合并，SQLite 索引仅作可丢弃缓存
- supersedes 机制表达知识更替，validate 处理多 agent 并行产生的分歧头
- 提供 CLI 与同步 JS API（搜索/列表/聚合/校验），零运行时依赖
- 无嵌入、无网络访问、无遥测，搜索为字面 Unicode 文本匹配

## 适用场景

- 让编码 agent 跨任务保留项目的决策与架构知识
- 多 agent 或多贡献者并行开发时合并并校验知识记录
- 在 CI 中校验知识库完整性与冲突头

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Encephalon gives coding agents durable, repository-local knowledge. Small JSON records travel with your code in Git;
> L7: Use it for decisions, architecture, conventions and repeatable workflows that would otherwise be lost between tasks.

## 星数曲线

```mermaid
xychart-beta
    title "marcoappio/encephalon 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-26"]
    y-axis "stars" 93 --> 96
    line [95, 94, 94]
```

2026-12-16 95 → 2026-12-26 94（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `752fc43d32ce` · [字段定义](../../DATASET.md)*
