# hud-evals/hud-python

⭐ 346 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/hud-evals/hud-python) · [官网](https://www.hud.ai) · 组织维护

**为 agent 开发者提供评测与 RL 环境框架**

HUD SDK 是用于评测与强化学习环境的框架：编写一次任务，即可用 Claude Code、Codex 或自研 agent 运行，并从每次运行获取奖励信号与完整 trace。提供 CLI（uv tool install）与 Python 库两种安装方式，需在 hud.ai 获取 API key；提供 coding、cua、blank 等环境模板，由 HUD 公司维护并面向企业提供定制环境与基准服务，MIT 许可发布。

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

- 一次编写任务，兼容 Claude Code / Codex / 自研 agent 运行
- 每次运行输出 reward 与完整 trace
- CLI 与 pip 库两种安装方式，提供多种环境模板
- 面向企业提供自定义环境与基准测试服务

## 适用场景

- 为 agent 搭建可复用的评测环境
- 构建带奖励信号的 RL 训练环境
- 团队规模化开发 agent 时定制环境与基准

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L3: The HUD SDK is the framework for evals and RL environments. Write a task once, run it with Claude Code, Codex or you
> L15: ## Install
> L19: uv tool install hud --python 3.12

## 星数曲线

```mermaid
xychart-beta
    title "hud-evals/hud-python 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 334 --> 347
    line [335, 336, 338, 339, 341, 342, 343, 344, 346, 345, 346]
```

2026-12-01 335 → 2026-12-30 346（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `622f6bbfcac9` · [字段定义](../../DATASET.md)*
