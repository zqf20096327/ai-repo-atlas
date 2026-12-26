# entireio/cli

⭐ 5,435 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/entireio/cli) · [官网](https://entire.io) · 组织维护

**把 AI agent 会话随 Git 提交留存为可搜索记录的 CLI**

Entire CLI 是 Entire Git 托管平台的终端入口：分发 Git 托管与 GitHub 镜像、Trail 变更评审（每次推送由评审 agent 打分）、以及持续记忆——通过 git hooks 捕获每个 agent 会话为 checkpoint，以 Trailer 关联到提交，存为独立 Git refs 而非分支提交。提供混合检索（语义+关键词）、插件机制与 API 直连。MIT 开源，支持 Claude Code、Codex、Cursor 等 agent 接入。会话转录会推送到 Git remote，公开仓库可被读取，靠尽力脱敏与私有 checkpoint 仓库缓解。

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

- git hooks 自动捕获 agent 会话为 checkpoint（提示词、转录、改动文件）
- entire search 对 checkpoints/commits/sessions 做语义+关键词混合检索
- Trail 评审 agent（风险/安全/漂移等预设）在每次推送时打分
- 自建 Git 托管：多区域镜像，GitHub 镜像仍触发原 Actions

## 适用场景

- 在仓库里留存和检索 AI agent 写代码的完整过程
- 团队评审合并请求时获得 agent 评分的变更总览
- 将 GitHub 仓库镜像到多区域供 agent 就近克隆

## 场景标签

`编码 Agent` `Agent 记忆` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: Entire is a Git forge built for agent–human collaboration. This CLI is how you and your agents use Entire from the t
> L9: - **Continuous memory** — capture every agent session as a checkpoint linked to your commits; entire-brain combines 
> L11: Works with Claude Code, Codex, Cursor, Copilot CLI, OpenCode, Antigravity, Factory AI Droid, Pi, and more, and exte

## 星数曲线

```mermaid
xychart-beta
    title "entireio/cli 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5349 --> 5445
    line [5357, 5362, 5363, 5368, 5373, 5377, 5380, 5384, 5383, 5390, 5394, 5400, 5409, 5411, 5412, 5415, 5414, 5418, 5421, 5422, 5423, 5428, 5432, 5437, 5435]
```

2026-11-27 5,357 → 2026-12-26 5,435（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ca80320c13ae` · [字段定义](../../DATASET.md)*
