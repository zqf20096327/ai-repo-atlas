# notque/vexjoy-agent

⭐ 452 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/notque/vexjoy-agent) · [官网](https://vexjoy.com) · 个人维护

**给 AI 编程 CLI 加统一技能路由与安全门控的工具包**

一套安装到 Claude Code、Codex、Antigravity CLI 等 AI 编程运行时中的技能/管线/hook 工具包，含 45 个技能、26 条管线、48 个 hook、172 个脚本。`/do` 路由器读取技能清单并按意图加载领域技能与执行模式，`/d` 借助 TypeSafe 的 Jev 做意图对齐校验后再派发；安装脚本向多个运行时目录写入技能与 hook，并在 git 工作流上启用阻断式安全门（禁止 main 直推、PR 审查与 CI 通过前禁止合并）。需要 Python 3.10+、git、bash，通过 install.sh 从源码安装。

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

- `/do` 路由器按意图分类并加载技能、验证门与执行模式
- `/d` 用 Jev 做独立意图对齐检查，凭 receipt 门控派发
- 阻断式安全 hook：main 直推、未经审查的 push/PR、CI 未过即合并均被拦截
- 跨 6 个 AI 编程 CLI（Claude Code/Codex/Antigravity/Factory/Reasonix/Hermes）分发技能与 hook

## 适用场景

- 让 AI 编程 CLI 在多步开发任务中稳定加载领域技能与验证流程
- 为团队仓库强制 PR 审查与 CI 门禁的安全工作流
- 在多个 AI 编程运行时间同步同一套技能与 hook 配置
- 用意图对齐检查防止模型偏离原始请求范围

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: AI coding CLIs fail in three predictable ways when left on autopilot: they ignore passive skill catalogs, cut verifi
> L9: 45 skills, 26 pipelines, 48 hooks, 172 scripts. Works across Claude Code (`/do`), Antigravity CLI (`/do`), Codex (`$

## 星数曲线

```mermaid
xychart-beta
    title "notque/vexjoy-agent 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-26", "2026-12-07"]
    y-axis "stars" 442 --> 453
    line [443, 448, 449, 450, 451, 452, 452]
```

2026-11-07 443 → 2026-12-07 452（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5fd6c325ddf4` · [字段定义](../../DATASET.md)*
