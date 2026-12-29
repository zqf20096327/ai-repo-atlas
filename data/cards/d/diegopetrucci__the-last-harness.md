# diegopetrucci/the-last-harness

⭐ 40 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/diegopetrucci/the-last-harness) · 个人维护

**面向软件工程师的终端 coding-agent 编排工具**

构建在 Pi 之上的 terminal harness（tlh），通过 architect-first 编排工作流组织 coding agent：用户与 architect 讨论调查并制定计划，计划编码为工单后由 developer 子代理实现、reviewer 自动审查、oracle/contrarian 提供独立第二意见。提供 architect/rush/product/bug-hunter 四类主代理、子代理运行预算与隔离子会话、Git/GitHub 状态 footer、自定义 skills/prompts/extensions 与按角色的 prompt 追加机制。安装通过官方脚本并做 SHA-256 校验；作者声明其默认较慢且 token 消耗相对较高。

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

- architect-first 编排：规划、工单分派、自动审查一条流程完成
- oracle/contrarian/reviewer 尝试运行在不同 provider 上以获得独立第二意见
- 四类主代理（architect/rush/product/bug-hunter）配合子代理隔离子会话与运行预算
- 支持自定义 skills/prompts/extensions，并发现 Claude Code 用户与项目技能目录

## 适用场景

- 把调查、规划、实现、审查交给编排好的 agent 流程，自己专注讨论方案
- 小修小补时用 rush 代理走轻量流程
- 修 bug 前先用只读的 bug-hunter 找根因
- 为团队项目追加按角色的项目级提示指令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: `tlh` (The Last Harness) is an opinionated harness built on top of Pi.
> L14: It achieves this via a custom orchestration workflow — you only interface with an architect, whom you engage as a s
> L80: TLH treats Anthropic, OpenAI Codex, and xAI as first-class direct providers. Bundled per-role model defaults are li

## 星数曲线

```mermaid
xychart-beta
    title "diegopetrucci/the-last-harness 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-21", "2026-12-29"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-11-30 39 → 2026-12-29 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `53f27326a2d5` · [字段定义](../../DATASET.md)*
