# notque/vexjoy-agent

⭐ 457 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/notque/vexjoy-agent) · [官网](https://vexjoy.com) · 个人维护

**为 AI 编码 CLI 提供技能路由、意图校验与安全门控的工具集**

面向 AI 编码 CLI 用户的技能与流程工具集：`/do` 路由器读取 43 个技能与 26 条管线的实时清单，按任务规模选择直答、主线程或派发 worker 执行；`/d` 通过 TypeSafe 的 Jev 对请求意图做独立对齐校验并签发回执；`/prompt` 将模糊请求编译为 5 行任务契约。安装脚本向多个 CLI 运行时目录写入技能、钩子与脚本，并启用阻止性安全门控（如禁止直接提交 main、CI 未通过禁止合并）。需 Python 3.10+、git、bash；Jev 插件需 TYPESAFE_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `/do` 路由器按任务规模选择执行模式并加载匹配技能与验证门
- `/d` 用 Jev 做独立意图对齐校验，回执存入 learning.db
- 阻止性安全钩子：main 分支禁提交、PR 合并前须 CI 通过
- 支持 Claude Code、Antigravity、Codex、Factory、Reasonix、Hermes、Cline 七个 CLI 运行时

## 适用场景

- 让 AI 编码 CLI 按技能清单与多阶段管线执行调试、审查、部署任务
- 防止模型偏离原始请求或跳过验证步骤
- 在团队仓库中强制提交/PR/合并的安全规则

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: AI coding CLIs fail in three predictable ways when left on autopilot: they ignore passive skill catalogs, cut verifi
> L9: 43 skills, 26 pipelines, 48 hooks, 189 scripts. Works across Claude Code (`/do`), Antigravity CLI (`/do`), Codex (`$
> L30: You do not need to memorize skill names or slash commands. `/do` reads the live catalog, loads the matching skills 

## 星数曲线

```mermaid
xychart-beta
    title "notque/vexjoy-agent 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 450 --> 458
    line [451, 452, 453, 454, 455, 457, 457]
```

2026-11-23 451 → 2026-12-22 457（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a10d1b54790f` · [字段定义](../../DATASET.md)*
