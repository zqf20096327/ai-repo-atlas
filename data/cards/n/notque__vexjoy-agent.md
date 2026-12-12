# notque/vexjoy-agent

⭐ 453 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/notque/vexjoy-agent) · [官网](https://vexjoy.com) · 个人维护

**给 AI 编码 CLI 加路由与安全门控的开发者工具包**

面向 Claude Code、Antigravity、Codex 等 AI 编码 CLI 的技能与流程工具包：/do 命令将自然语言请求路由到匹配的领域技能与流水线，按任务规模选择执行模式；/d 借助 TypeSafe Jev 做意图对齐校验；附 42 个技能、26 条流水线、48 个钩子，并以硬性钩子阻止直推 main、CI 未过合并等操作。安装脚本向多个运行时目录部署技能与钩子，需 Python 3.10+、git、bash。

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

- /do 路由器读取技能清单并按任务规模选择执行模式
- /d 用 TypeSafe Jev 做独立意图对齐校验并生成回执
- 硬性钩子阻止直推 main、未审 PR、CI 未过合并
- 同一套技能同步部署到 6+ 个 AI 编码 CLI 的运行时目录

## 适用场景

- 让 AI 编码 CLI 按既定流程执行调试、测试、PR 审查
- 防止模型静默扩大或缩小任务范围
- 为多套 AI 编码 CLI 统一部署技能与安全门控
- 用预设约束编译模糊需求为任务契约

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: AI coding CLIs fail in three predictable ways when left on autopilot: they ignore passive skill catalogs, cut verifi
> L9: 42 skills, 26 pipelines, 48 hooks, 177 scripts. Works across Claude Code (`/do`), Antigravity CLI (`/do`), Codex (`$

## 星数曲线

```mermaid
xychart-beta
    title "notque/vexjoy-agent 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-18", "2026-11-26", "2026-12-10", "2026-12-12"]
    y-axis "stars" 448 --> 454
    line [449, 450, 451, 452, 453, 453]
```

2026-11-13 449 → 2026-12-12 453（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3256a5a29d7d` · [字段定义](../../DATASET.md)*
