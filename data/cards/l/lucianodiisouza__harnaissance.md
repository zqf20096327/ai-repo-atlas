# lucianodiisouza/harnaissance

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/lucianodiisouza/harnaissance) · [官网](https://apps.oprimo.dev) · 个人维护

**自托管编码 Agent 编排器：拆任务派发 worker 并验证**

面向开发者的自托管编码 Agent 编排工具，灵感来自 Coolify，一条命令装在 VPS 或本地。当前实现种子功能：为任务创建隔离 git worktree，打包精简上下文（仓库规则文件、任务定制地图、任务相关文件），调用官方 Claude Code CLI 执行，随后跑 harn.toml 定义的检查命令，失败时仅回传压缩错误并续用同一会话重试（默认 3 次），每步验证后提交并记录 attempts/tokens/成本到 JSONL。附带 harn eval 基准套件（--repeat、Welch 区间对比、从历史提交生成用例）与结果指标 API。队列、planner 与 VPS 模式明确未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每任务隔离 git worktree + 分支，结果留分支待人工审查合并
- 上下文打包与压缩错误重试（默认 max_attempts=3）省 token
- 可选 Claude Code 沙箱模式（macOS sandbox-exec / Linux bwrap+socat）
- harn eval 提供 --repeat、95% 置信区间对比与历史提交生成用例

## 适用场景

- 让编码 Agent 在隔离 worktree 里并行处理任务
- 用固定检查命令自动验证 Agent 每步产出
- 对 Agent 改动做可复现基准评测与成本统计

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L3: **harness + renaissance.** An open source, self-hosted orchestrator for coding agents, in the spirit of Coolify: one
> L17: 3. Runs the official Claude Code CLI in the worktree: `claude -p --output-format json --append-system-prompt <conte
> L77: ```sh

## 星数曲线

```mermaid
xychart-beta
    title "lucianodiisouza/harnaissance 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 0 --> 45
    line [3, 12, 15, 16, 17, 18, 19, 20, 30, 34, 36, 39, 41, 42, 42]
```

2026-12-03 3 → 2027-01-01 42（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `9bfb0d0b0003` · [字段定义](../../DATASET.md)*
