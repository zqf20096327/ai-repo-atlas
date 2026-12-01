# hud-evals/hud-python

⭐ 335 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/hud-evals/hud-python) · [官网](https://www.hud.ai) · 组织维护

**为 AI agent 构建强化学习环境与评测的平台**

HUD 是一个用于构建 AI agent 强化学习环境的平台，覆盖 coding、browser 与 computer-use 场景。核心机制是协议优先：环境与 agent 之间仅交换 manifest、tasks.start（返回提示）与 tasks.grade（返回奖励），使任意模型或 harness 可接入任意环境。用户以 @env.template() 定义模板生成 Task，通过 hud deploy 构建镜像并在平台注册，经 hud eval 跨模型运行评测；每次评测记录为 trace。提供 CLI 与 Python 库两种安装方式，按 MIT 许可发布。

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

- 协议优先设计：manifest + tasks.start + tasks.grade 三要素接口
- 四类 capability：ssh/mcp/cdp/rfb（VNC computer-use）
- hud CLI 从模板初始化环境、构建部署、远程运行评测
- 原生附带 Claude Code、Codex 及 OpenAI 兼容端点的 harness

## 适用场景

- 为 agent 训练（如 GRPO）构建可复用的 RL 环境
- 在统一任务集上跨多个模型运行评测并对比 trace
- 封装需要 shell、浏览器或 GUI 操作能力的 agent 任务

## 场景标签

`强化学习` `模型评测` `编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: HUD is a platform for building RL environments for AI agents, across coding, browser, and computer-use. Define an en
> L46: HUD is **protocol-first**. An agent and an environment exchange just three things: a **manifest** (the environment'
> L101: **Ships natively:** Claude Code, Codex, and Pi (any OpenAI-compatible endpoint) via `create_agent("claude-sonnet-4

## 星数曲线

```mermaid
xychart-beta
    title "hud-evals/hud-python 星数(近 15 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-01"]
    y-axis "stars" 319 --> 336
    line [320, 321, 322, 320, 323, 327, 328, 329, 330, 329, 330, 331, 333, 335, 335]
```

2026-10-29 320 → 2026-12-01 335（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `664f2f1f7d18` · [字段定义](../../DATASET.md)*
