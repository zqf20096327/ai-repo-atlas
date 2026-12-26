# reacher-z/HarnessBench

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/reacher-z/HarnessBench) · [官网](https://pypi.org/project/harness-bench/) · 个人维护

**固定基座模型、对比 agent harness 的在线任务基准工具**

与 ClawBench 共享 153 个日常在线任务池、容器基础镜像、5 层记录栈与评测管线的姊妹项目：固定基座模型这一变量，在不同 agent harness（Python/Node/Rust/Web 四种运行时共 6 个）之间运行同一任务并比较结果。每个 harness 在独立容器中运行，云端 harness 需环境变量凭据、缺凭据自动跳过；输出统一格式记录并用 DOM-match + LLM judge 评分，可本地渲染 leaderboard。以 uv 安装的 CLI 提供，依赖 Python 3.11+、uv 与 Docker/Podman。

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

- 6 个 harness、4 种运行时、153 个共享任务、15 个类别
- 每 harness 一个独立容器，共享 clawbench/base 镜像保证栈一致
- 5 层记录（MP4/截图/actions.jsonl/requests.jsonl/agent-messages.jsonl）+ CDP 拦截
- 三文件（Dockerfile+setup.sh+run.sh）插件入口点即可注册自定义 harness

## 适用场景

- 在同一模型下比较不同 agent harness 完成日常在线任务的表现
- 用 20 任务 Lite 子集低成本获得 harness 间对比信号
- 为自研 agent harness 注册进统一评测管线生成 leaderboard

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7:  The Benchmark for Comparing Agent Harnesses on Everyday Online Tasks
> L65: Point your coding agent (Claude Code, Cursor, Copilot, etc.) at `AGENTS.md` and prompt away. HarnessBench shares Cl
> L222: Evaluation is inherited verbatim from ClawBench -- post-session judge comparing agent trajectories against human r

## 星数曲线

```mermaid
xychart-beta
    title "reacher-z/HarnessBench 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-13", "2026-12-23", "2026-12-26"]
    y-axis "stars" 65 --> 70
    line [66, 67, 68, 69, 69]
```

2026-11-27 66 → 2026-12-26 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `9c4618fb9561` · [字段定义](../../DATASET.md)*
