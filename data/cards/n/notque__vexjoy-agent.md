# notque/vexjoy-agent

⭐ 459 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/notque/vexjoy-agent) · [官网](https://vexjoy.com) · 个人维护

**为 Claude Code 等 AI 编码 CLI 提供技能路由、流程管控与安全门禁的工具包**

一套安装到多个 AI 编码 CLI（Claude Code、Antigravity、Codex、Factory、Reasonix、Hermes、Cline）的技能/管线/hook 工具包，包含 37 个技能、18 条管线、48 个 hook、185 个脚本。`/do` 命令将自然语言请求分类并路由到对应技能与执行模式；`/d` 借助 TypeSafe Jev 做意图对齐校验；`/prompt` 把模糊请求编译为任务契约。安装脚本向 `~/.claude/` 等运行时目录写入文件并注册阻止性安全 hook（如禁止直接提交 main、CI 未通过禁止合并）。需 Python 3.10+、git、bash。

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

- `/do` 路由器读取技能清单并按任务规模分派执行模式
- 48 个 hook 中的阻止性安全门禁（commit/push/merge 拦截）
- 支持 7 个 AI 编码 CLI，按 Tier 1/Tier 2 划分支持级别
- `/d` 用 TypeSafe Jev 独立校验意图并存储对齐回执

## 适用场景

- 让 AI 编码 CLI 按既定流程完成调试、测试、PR 审查等任务
- 阻止 AI 助手直接提交 main 或在 CI 未通过时合并 PR
- 约束 AI 对请求范围的偏离（避免扩大或缩小改动范围）

## 场景标签

`编码 Agent` `代码审查` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: 37 skills, 18 pipelines, 48 hooks, 185 scripts. Works across Claude Code (`/do`), Antigravity CLI (`/do`), Codex (`$
> L177: `AGENTS.md` is the single canonical rule file, and Claude Code, Antigravity CLI, and Codex all read it natively. T
> L179: |Tier|CLI|Entry point|Support level|

## 星数曲线

```mermaid
xychart-beta
    title "notque/vexjoy-agent 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 451 --> 460
    line [452, 453, 454, 455, 457, 458, 459, 459]
```

2026-12-02 452 → 2026-12-31 459（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4f5ab06098b7` · [字段定义](../../DATASET.md)*
