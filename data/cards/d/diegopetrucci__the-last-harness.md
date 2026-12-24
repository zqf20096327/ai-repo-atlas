# diegopetrucci/the-last-harness

⭐ 40 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/diegopetrucci/the-last-harness) · 个人维护

**基于 Pi 的终端 coding-agent 编排工具（tlh）**

`tlh` 是构建在 Pi 之上的终端工具，为软件工程师提供 agent 编排工作流：用户只与 architect 角色交互讨论与规划，规划通过后由 developer/reviewer 等子 agent 自动完成实现与预审查，内置 architect/rush/product/bug-hunter 四种主要工作流角色与 librarian、oracle、contrarian 等子 agent。支持自定义 skills、prompts、extensions 与项目级 per-agent 指令追加，通过 shell 安装脚本分发，官方发布版校验 SHA-256。README 声明其默认偏慢且 token 消耗较高，定位为长时间运行工具。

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

- architect-first 工作流：规划讨论后由子 agent 自动接管实现与预审查
- 四种主要角色（architect/rush/product/bug-hunter）与 oracle/contrarian 独立第二意见子 agent
- 直接接入 Anthropic、OpenAI Codex、xAI 作为一等模型提供方
- 支持用户级与项目级自定义 skills/prompts/extensions/子 agent

## 适用场景

- 把规划好的开发任务交给子 agent 编排实现，减少手动调工具与跑命令
- 在写代码前用 architect 角色 investigation、找问题、拆分工单
- 通过 oracle/contrarian 子 agent 获取独立的第二意见

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: `tlh` (The Last Harness) is an opinionated harness built on top of Pi.
> L14: It achieves this via a custom orchestration workflow — you only interface with an architect, whom you engage as a s
> L80: TLH treats Anthropic, OpenAI Codex, and xAI as first-class direct providers. Bundled per-role model defaults are li

## 星数曲线

```mermaid
xychart-beta
    title "diegopetrucci/the-last-harness 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-21", "2026-12-24"]
    y-axis "stars" 38 --> 41
    line [40, 39, 40, 40]
```

2026-11-25 40 → 2026-12-24 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6178f59c4528` · [字段定义](../../DATASET.md)*
