# sprngr/rubber-duck

⭐ 10 · Shell · MIT · 推送 2026-11-22 · [GitHub](https://github.com/sprngr/rubber-duck) · 个人维护

**为开发者的 AI 编码代理提供苏格拉底式决策辅助技能包**

面向 AI 辅助开发流程的技能与代理打包项目：通过 16 个 skills（duck-debug/duck-review/duck-patch/duck-design 等）与 rubber-duck 主代理，让 Claude Code、Copilot、OpenCode 等编码代理在执行前先澄清问题、限定修改范围、经显式批准门控后再改代码。采用文件数分阶段限制（如骨架 6 文件、实现 2 文件），修改动作需回复 approve 才执行。安装方式为 npx skills add 或 curl/PowerShell 脚本，可选 session-start hook 与 extras 技能。限制：仅提供指令与脚本，非硬性系统约束，LLM 仍可能越界。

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

- 16 个技能（12 默认 + 4 extras）按 canonical name 或 quack 意图路由
- 每个修改动作停止于显式批准门，回复 approve 才执行
- 分阶段文件数上限约束修改范围（6/4/2 文件）
- 支持 Claude Code、Copilot CLI/VS Code、OpenCode 三类目标

## 适用场景

- 让 AI 编码代理在动手前先澄清需求与范围
- 减少 AI 生成代码中事后才发现的错误假设
- 对代理的修改进行显式审批与风险优先审查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L96:  A typical session walks one loop: plan, implement, revise, verify, ship. You stay in control at every step — scope
> L121: > Full install provides `rubber-duck` agent that invokes `duck-policy` skill by default + `duckling` subagent to w
> L135: Replace `"<target>"` with one or more of: `opencode`, `copilot`, `claude` (comma-separated in quotes).

## 星数曲线

```mermaid
xychart-beta
    title "sprngr/rubber-duck 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-04 10 → 2026-12-05 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1708477d58dc` · [字段定义](../../DATASET.md)*
