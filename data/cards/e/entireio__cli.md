# entireio/cli

⭐ 5,414 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/entireio/cli) · [官网](https://entire.io) · 组织维护

**捕获 AI agent 会话并关联提交的 Git 工作流 CLI**

Entire CLI 是 Entire Git 平台的命令行工具：提供分布式 Git 托管与 GitHub 镜像、按区域/集群复制仓库；通过 git hooks 捕获 agent 会话为 checkpoint（提示词、转录、改动文件），以 Git refs 形式随代码推送；Trail 功能在每次推送时由项目评审 agent 打分并汇总发现；支持对 checkpoint、提交与会话做语义+关键词混合检索。会话转录默认推送到 Git 远端，公开仓库他人可读，内置尽力而为的密钥脱敏。MIT 许可，要求系统装有 Git。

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

- 将 agent 会话捕获为 checkpoint 并以 Entire-Checkpoint trailer 关联提交
- Trail 评审机制：risk/security/drift 等评审 agent 在每次推送时打分
- checkpoint、提交与会话的语义+关键词混合检索
- 支持 Claude Code、Codex、Cursor、Copilot CLI 等多种 agent 的 hook 接入

## 适用场景

- 记录代码仓库中每段代码是如何被 agent 写出来的
- 以评审 agent 的评估结果代替单纯 diff 审查
- 在多区域托管仓库以贴近 agent 运行位置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Entire is a Git forge built for agent–human collaboration. This CLI is how you and your agents use Entire from the t
> L9: - **Continuous memory** — capture every agent session as a checkpoint linked to your commits; entire-brain combines 
> L11: Works with Claude Code, Codex, Cursor, Copilot CLI, OpenCode, Antigravity, Factory AI Droid, Pi, and more, and exte

## 星数曲线

```mermaid
xychart-beta
    title "entireio/cli 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 5334 --> 5422
    line [5341, 5342, 5344, 5349, 5353, 5354, 5351, 5352, 5354, 5357, 5362, 5363, 5368, 5373, 5377, 5380, 5384, 5383, 5390, 5394, 5400, 5409, 5411, 5412, 5415, 5414]
```

2026-11-17 5,341 → 2026-12-16 5,414（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `20fd9ecd78d4` · [字段定义](../../DATASET.md)*
