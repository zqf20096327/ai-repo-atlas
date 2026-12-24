# PageAI-Pro/ralph-loop

⭐ 361 · Shell · MIT · 推送 2026-12-06 · [GitHub](https://github.com/PageAI-Pro/ralph-loop) · [官网](https://ralphloop.sh) · 组织维护

**长时运行 AI agent 循环工具：按任务清单迭代完成开发任务**

以可改脚本形式提供的 Ralph Wiggum Loop 实现：先用 prd-creator 技能从需求生成 PRD 与任务清单，再在 Docker Sandboxes 沙箱中循环调用 agentic AI CLI，每轮选取一个任务、实现、测试并提交，直到任务全部通过或达到最大迭代数。提供失败迭代计数、清理钩子、DECISIONS.md 决策记录、STEERING.md 运行中干预、promise 标签状态通信与退出码机制。默认搭配 Claude Code，支持更换其他 agentic CLI；默认假定 TypeScript/Playwright/Vitest/ESLint/Prettier 工具链。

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

- 每轮选取任务、实现、冒烟测试、运行测试并提交的自动循环
- 在 Docker Sandboxes 沙箱中运行 agent，可无人值守
- PRD 与任务清单生成（prd-creator 技能）及任务依赖排序
- 运行中通过 STEERING.md 介入、promise 标签与退出码报告状态

## 适用场景

- 让 agent 按任务清单连续数天自主完成开发工作
- 从非结构化需求生成 PRD 并拆解为可执行任务
- 在沙箱中无人值守运行 agent 并跟踪每轮进度与日志

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Ralph is a long-running AI agent loop. Ralph automates software development tasks by iteratively working through a t
> L9: This is an implementation that actually works, containing a hackable script so you can configure it to your env and 
> L87: Ralph runs your agent in a Docker sandbox, so it can work unattended without touching the rest of your machine.

## 星数曲线

```mermaid
xychart-beta
    title "PageAI-Pro/ralph-loop 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 345 --> 361
    line [346, 347, 348, 349, 351, 352, 353, 354, 355, 356, 354, 355, 356, 359, 360, 360]
```

2026-11-25 346 → 2026-12-24 360（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `71637e106441` · [字段定义](../../DATASET.md)*
