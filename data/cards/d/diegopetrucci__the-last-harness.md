# diegopetrucci/the-last-harness

⭐ 40 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/diegopetrucci/the-last-harness) · 个人维护

**面向软件工程师的终端 Agent 编排 harness：规划、委派与自动评审**

构建在 Pi 之上的终端工具，提供 architect、rush、product、bug-hunter 等主 Agent 与多个子 Agent（developer、reviewer、librarian、oracle、contrarian 等）。用户与 architect 讨论并确认计划后，由它委派工单、自动触发评审，无需手动跑命令或管理上下文。默认设计为长时间运行、token 消耗较高的工作方式。安装通过官方 release 脚本并校验 SHA-256。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- architect 先规划、developer 实现、reviewer 自动评审的编排流程
- oracle/contrarian 尝试在不同 provider 上运行以保证独立第二意见
- 子 Agent 各自有运行时预算，会话相互隔离
- 支持自定义 skills/prompts/extensions 及 Claude Code 技能目录发现

## 适用场景

- 先与 architect 探索并制定计划，再交给 agent 自动实现
- 快速修复用 rush、定位根因用 bug-hunter
- 给特定角色追加项目级提示词规范其输出

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: `tlh` (The Last Harness) is an opinionated harness built on top of Pi.
> L14: It achieves this via a custom orchestration workflow — you only interface with an architect, whom you engage as a s
> L80: TLH treats Anthropic, OpenAI Codex, and xAI as first-class direct providers. Bundled per-role model defaults are li

## 星数曲线

```mermaid
xychart-beta
    title "diegopetrucci/the-last-harness 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-21", "2027-01-02"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-12-04 39 → 2027-01-02 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1f717678cccf` · [字段定义](../../DATASET.md)*
