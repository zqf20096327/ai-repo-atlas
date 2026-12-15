# notque/vexjoy-agent

⭐ 454 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/notque/vexjoy-agent) · [官网](https://vexjoy.com) · 个人维护

**为 AI 编程 CLI 提供技能路由、验证门与安全钩子的工具包**

面向 Claude Code、Codex、Antigravity CLI 等 AI 编程工具的技能与工作流工具包：43 个技能、26 条 pipeline、47 个 hook、179 个脚本。通过 /do 路由器读取技能清单并按任务规模分派执行，/d 借助 TypeSafe Jev 做意图对齐校验，/prompt 编译模糊请求为任务契约。安装脚本向多个运行时目录写入技能与钩子，并启用阻止性安全门（禁止直接提交 main、CI 未通过禁止合并等）。需要 Python 3.10+、git、bash。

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

- /do 路由器按意图分类加载技能并选择执行模式（纯问答/简单任务/子代理分派）
- /d 使用 TypeSafe Jev 独立校验意图对齐并按凭据门控分派
- 阻止性硬钩子：main/master 提交拦截、CI 未通过禁止合并等
- 跨 7 个运行时同步技能与钩子，安装器提供 --dry-run/--rollback 等标志

## 适用场景

- 让 AI 编程 CLI 按任务自动加载对应领域技能与验证规则
- 在 PR 流程中强制先跑审查与测试再允许提交和合并
- 用意图对齐校验拦截模型偏离原始请求的修改
- 用 /prompt 把模糊需求编译成带验证命令的任务契约

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: 43 skills, 26 pipelines, 47 hooks, 179 scripts. Works across Claude Code (`/do`), Antigravity CLI (`/do`), Codex (`$
> L7: AI coding CLIs fail in three predictable ways when left on autopilot: they ignore passive skill catalogs, cut verifi

## 星数曲线

```mermaid
xychart-beta
    title "notque/vexjoy-agent 星数(近 6 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-26", "2026-12-10", "2026-12-13", "2026-12-15"]
    y-axis "stars" 449 --> 455
    line [450, 451, 452, 453, 454, 454]
```

2026-11-16 450 → 2026-12-15 454（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `7a6d0a2008f3` · [字段定义](../../DATASET.md)*
