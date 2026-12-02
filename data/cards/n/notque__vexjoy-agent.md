# notque/vexjoy-agent

⭐ 452 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/notque/vexjoy-agent) · [官网](https://vexjoy.com) · 个人维护

**给 AI 编码 CLI 加技能路由与安全门控的工具包**

面向 Claude Code、Codex、Antigravity 等 AI 编码 CLI 的技能与工作流工具包：以 `/do` 命令作为前置路由，读取技能清单并按任务规模选择执行模式；`/d` 通过 TypeSafe Jev 做意图对齐校验；`/prompt` 将模糊请求编译为任务契约。包含 43 个技能、26 条流水线、48 个 hook，安装脚本向多个运行时目录写入技能、钩子并启用硬性安全门（如禁止 main 分支直接提交）。要求 Python 3.10+、git、bash。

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

- /do 路由按任务规模选择问答、主线程或子代理执行模式
- 48 个 hook 提供阻塞式安全门：禁止 main/master 直推、PR 合并前 CI 必须通过
- 43 个技能与 26 条流水线，安装到多个 CLI 运行时目录
- 安装脚本支持 --dry-run/--uninstall/--rollback 等回退选项

## 适用场景

- 让 AI 编码代理按领域技能执行调试、测试与 PR 流程
- 在多个 AI 编码 CLI 之间统一技能与钩子配置
- 阻止代理直接提交 main、绕过评审或在 CI 未过时合并 PR

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: AI coding CLIs fail in three predictable ways when left on autopilot: they ignore passive skill catalogs, cut verifi
> L9: 43 skills, 26 pipelines, 48 hooks, 167 scripts. Works across Claude Code (`/do`), Antigravity CLI (`/do`), Codex (`$

## 星数曲线

```mermaid
xychart-beta
    title "notque/vexjoy-agent 星数(近 9 点)"
    x-axis ["2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-26", "2026-12-02"]
    y-axis "stars" 442 --> 453
    line [443, 444, 443, 448, 449, 450, 451, 452, 452]
```

2026-10-30 443 → 2026-12-02 452（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `cc068af93d69` · [字段定义](../../DATASET.md)*
