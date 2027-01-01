# chncaesar/opencode-plugin-memory

⭐ 15 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/chncaesar/opencode-plugin-memory) · 个人维护 · 中文 README

**OpenCode 插件：LLM 提议项目记忆，人工合 PR 才生效**

面向 OpenCode 2.x 的 TypeScript 插件，为 LLM 会话提供持久化记忆：全局存储（用户私有仓库，注入每个会话）与项目存储（仓库内 memory/ 目录）。LLM 只能将提议写入 git-ignore 的暂存目录，由本地 bot 开启 pull request，人工合并后才成为共享记忆，代理本身不持有仓库凭据。无云依赖、无向量数据库。另支持在 Google Antigravity 中只读访问同一记忆。安装为 npm 插件，文档站提供完整指南。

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

- 合并 PR 是记忆生效的唯一审批门：LLM 永远不直接写共享记忆
- 全局与项目双存储，各自独立暂存、发布与审计
- 提议、已实现规则以 retired 状态归档并记录原因
- 无云依赖、无向量数据库，代理不持有仓库凭据

## 适用场景

- 让 AI 助手跨仓库保留我对工具/API 的经验与偏好
- 团队在仓库中共享架构约定与业务定义，且内容由人工审核
- 防止 AI 写入的错误或有害记忆悄悄变成共享知识

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: PR-gated persistent memory for OpenCode (with read-only support for Google Antigravity): global knowledge that follo
> L31: 3. A human reviews the PR and merges it. Merge is the gate.
> L42: This plugin supports OpenCode 2.x only. See the user guide for manual config entries, local-clone installs, and all

## 星数曲线

```mermaid
xychart-beta
    title "chncaesar/opencode-plugin-memory 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 36
    line [14, 34, 21, 14, 15, 15]
```

2026-12-04 14 → 2027-01-01 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `15cc93ea0996` · [字段定义](../../DATASET.md)*
