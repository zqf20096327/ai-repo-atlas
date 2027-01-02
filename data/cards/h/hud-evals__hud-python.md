# hud-evals/hud-python

⭐ 348 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/hud-evals/hud-python) · [官网](https://www.hud.ai) · 组织维护

**给 agent 开发者提供的评测与强化学习环境框架**

HUD SDK 是用于评测和强化学习环境的框架：开发者编写一次任务定义，即可交给 Claude Code、Codex 或自有 agent 运行，每次运行返回奖励信号与完整 trace。通过 PyPI 提供 CLI 与 Python 库两种安装方式，需在 hud.ai 获取 API key 并配置环境变量。提供 hud init 脚手架与多种环境模板（含 cua 桌面环境、blank 空白模板），另有文档、CLI 参考与企业定制服务入口，采用 MIT 许可。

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

- 一次编写任务，多 agent 运行并返回奖励与完整 trace
- 提供 CLI 与 Python 库两种安装形态（uv tool / pip）
- hud init 脚手架含 cua、blank 等环境模板
- 面向企业团队提供定制环境与基准服务

## 适用场景

- 为 agent 搭建可复用的评测任务与环境
- 运行强化学习（RL/GRPO）训练环境并获取奖励信号
- 在桌面操作（cua）等模板上测试自己的 agent

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L3: The HUD SDK is the framework for evals and RL environments. Write a task once, run it with Claude Code, Codex or you
> L15: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "hud-evals/hud-python 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 335 --> 349
    line [336, 338, 339, 341, 342, 343, 344, 346, 345, 346, 347, 348, 348]
```

2026-12-04 336 → 2027-01-02 348（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2a68d9352e59` · [字段定义](../../DATASET.md)*
