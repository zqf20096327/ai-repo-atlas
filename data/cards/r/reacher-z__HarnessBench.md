# reacher-z/HarnessBench

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/reacher-z/HarnessBench) · [官网](https://pypi.org/project/harness-bench/) · 组织维护 · 中文 README

**固定基础模型、对比 agent harness 的在线任务基准**

与 ClawBench 共享同一评测管线的姊妹项目：固定基础模型、变换 agent harness，在同一套 153 个日常在线任务池（15 类）上运行 6 个具名 harness（覆盖 Python/Node/Rust/Web 四种运行时），每个 harness 运行在独立容器中，输出统一的五层记录（录屏、截图、actions/requests/agent-messages），用与 ClawBench 相同的 DOM-match + LLM judge 评分并渲染排行榜。需 Python 3.11+、uv 和 Docker 或 Podman；云端 harness 需凭据、缺凭据时自动跳过；提供 20 任务的 Lite 子集降低运行成本。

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

- 6 个 harness × 153 共享任务，每 harness 独立容器（Python/Node/Rust/Web）
- 复用 ClawBench 的五层记录与 DOM-match + LLM judge 评分管线
- 通过 clawbench.harnesses entry-point 插件机制可自行注册新 harness
- fixtures/lite.txt 提供 20 任务子集（约 80-120 triples）

## 适用场景

- 固定模型后对比不同 agent harness 在订餐/订票/求职等任务上的表现
- 为社区贡献新 harness 并纳入统一排行榜
- 通过逐对观看录屏观察不同 harness 行为差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7:  The Benchmark for Comparing Agent Harnesses on Everyday Online Tasks
> L34:  Install &rarr; List &rarr; Run. &nbsp; Reuses ClawBench's pipeline. &nbsp; Cloud harnesses opt-in via env vars.
> L222: Evaluation is inherited verbatim from ClawBench -- post-session judge comparing agent trajectories against human r

## 星数曲线

```mermaid
xychart-beta
    title "reacher-z/HarnessBench 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-12-04", "2026-12-13", "2026-12-17"]
    y-axis "stars" 63 --> 69
    line [64, 65, 66, 67, 68, 68]
```

2026-11-18 64 → 2026-12-17 68（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `4c802dba651c` · [字段定义](../../DATASET.md)*
