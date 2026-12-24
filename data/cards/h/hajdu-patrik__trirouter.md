# hajdu-patrik/trirouter

⭐ 126 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/hajdu-patrik/trirouter) · [官网](https://trirouter.vercel.app) · 个人维护

**为 Claude Code、Codex、Antigravity 提供逐请求提示路由与多智能体编排**

一个运行在每次提示发出之前的路由层：对单个请求决定使用哪个模型与推理档位、允许多少个并行辅助智能体（严格 token 预算）、匹配哪个技能（三方共享的 ~/.skills 目录）、回答语言，并在请求不可逆时要求先确认，同时保护进行中的工作不被中断。模型与档位通过生成的 worker agent 强制执行而非建议。决策可由 JEV（配置 TypeSafe token 或 OpenRouter key）驱动，无 key 时回退到内置本地分类器开箱即用。纯 Python 标准库实现，提供 CLI 与 pytest 评测套件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对每个请求路由模型、推理档位、并行智能体数与回答语言
- 通过 hooks 与 MCP 工具接入 Claude Code、Codex、Antigravity 的 CLI/桌面/远程表面
- ~/.skills 共享技能目录，SkillSpector 扫描第三方技能并隔离可疑项
- 无 JEV key 时内置本地分类器，开箱即用

## 适用场景

- 在 Claude Code、Codex、Antigravity 三个工具间统一控制模型选择与成本
- 限制并行智能体数量以守住 token 预算
- 在多个工具间共享同一份技能目录
- 从脚本获取单个提示的路由决策（trirouter route --json）

## 场景标签

`多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **trirouter** runs before every prompt you send to Claude Code, OpenAI Codex or Google Antigravity –
> L21: TypeSafe token or an OpenRouter key; without one a built-in local classifier decides, so everything works out
> L78: **Model and effort are enforced, not suggested.** No tool lets a hook switch the running model, so trirouter

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/trirouter 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 84 --> 129
    line [88, 87, 89, 91, 93, 95, 97, 98, 102, 104, 106, 111, 109, 111, 112, 113, 117, 119, 122, 123, 124, 125, 126, 126]
```

2026-11-25 88 → 2026-12-24 126（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `47ec56d22cf6` · [字段定义](../../DATASET.md)*
