# entireio/cli

⭐ 5,422 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/entireio/cli) · [官网](https://entire.io) · 组织维护

**面向 agent 协作的 Git 托管平台 CLI：将 AI 会话记录为可检索检查点**

Entire 的终端客户端，围绕 Git 工作流提供三类机制：托管/镜像仓库（含区域副本）、Trails 变更评审（agent 在每次 push 时按预设项目 agent 打分并生成 findings）、持续记忆（每个含 agent 工作的 commit 生成 checkpoint，保存 prompt、transcript 与改动文件，以 Git refs 存储）。支持 Claude Code、Codex、Cursor 等多种 agent，通过 git hooks 接入。需要 Git 2.29+；checkpoint 会推送到远端，公开仓库他人可读，仅做尽力密钥脱敏。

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

- 通过 git hooks 捕获 agent 会话为 checkpoint，与 commit 关联并推为 Git refs
- 混合（语义+关键词）搜索 checkpoints、commits 与 sessions
- Trails：agent 评审（风险/置信度/漂移/安全等预设）在每次 push 打分
- GitHub 镜像保持 GitHub 为源头，push 仍触发 GitHub Actions

## 适用场景

- 记录仓库中代码由哪些 agent 会话生成并事后检索
- 镜像 GitHub 仓库到多区域集群供 agent 就近 clone/push
- 用评审 agent 在每次 push 时生成变更 findings
- 恢复某分支的历史 agent 会话继续工作

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Entire is a Git forge built for agent–human collaboration. This CLI is how you and your agents use Entire from the t
> L9: - **Continuous memory** — capture every agent session as a checkpoint linked to your commits; entire-brain combines 
> L11: Works with Claude Code, Codex, Cursor, Copilot CLI, OpenCode, Antigravity, Factory AI Droid, Pi, and more, and exte

## 星数曲线

```mermaid
xychart-beta
    title "entireio/cli 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 5344 --> 5429
    line [5353, 5354, 5351, 5352, 5354, 5357, 5362, 5363, 5368, 5373, 5377, 5380, 5384, 5383, 5390, 5394, 5400, 5409, 5411, 5412, 5415, 5414, 5418, 5421, 5422, 5422]
```

2026-11-21 5,353 → 2026-12-20 5,422（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e53fbf6d7f6b` · [字段定义](../../DATASET.md)*
