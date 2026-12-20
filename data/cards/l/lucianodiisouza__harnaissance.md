# lucianodiisouza/harnaissance

⭐ 36 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/lucianodiisouza/harnaissance) · [官网](https://apps.oprimo.dev) · 个人维护

**自托管编码 agent 编排器：拆任务派发给 Claude Code 等并自动验证**

以 Coolify 精神构建的开源自托管编排器，一条命令可在 VPS 或本地安装。当前种子版本（harn run）在隔离的 git worktree 中运行官方 Claude Code CLI：打包仓库规则文件与生成的仓库地图作为上下文，执行 harn.toml 中定义的检查命令，失败时仅回传压缩错误并复用同一会话重试（默认 max_attempts=3），每步验证后提交，运行日志以 JSONL 记录 tokens 与成本。附 harn eval 基准套件，支持从历史提交生成用例、--repeat 置信区间比较与落地后回退/返工指标。要求 Rust 与已登录的 Claude Code；队列、planner、VPS 模式尚未实现。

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

- 在隔离 git worktree 中运行官方 Claude Code CLI，凭据不由 harn 读取或存储
- 可执行的定义完成（executable definition of done）：检查失败仅回传压缩错误并续会话重试
- harn eval 基准套件：--repeat 的 Welch 95% 区间比较与 --from-history 自动生成用例
- 可选 sandbox 模式限定写入目录与网络范围（macOS 需 sandbox-exec，Linux 需 bwrap+socat）

## 适用场景

- 让编码 agent 并行处理仓库中拆分的任务并自动验证后提交到分支
- 对 agent 版本改动跑固定基准套件，比较 attempts/tokens/cost 是否变化
- 统计已落地任务在窗口期内的回退率与返工修复率

## 场景标签

`编码 Agent` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **harness + renaissance.** An open source, self-hosted orchestrator for coding agents, in the spirit of Coolify: one
> L17: 3. Runs the official Claude Code CLI in the worktree: `claude -p --output-format json --append-system-prompt <conte
> L25: Not yet here, on purpose: queue, planner, VPS mode.

## 星数曲线

```mermaid
xychart-beta
    title "lucianodiisouza/harnaissance 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 39
    line [3, 12, 15, 16, 17, 18, 19, 20, 30, 34, 36, 36]
```

2026-12-03 3 → 2026-12-20 36（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `0a544cc182b4` · [字段定义](../../DATASET.md)*
