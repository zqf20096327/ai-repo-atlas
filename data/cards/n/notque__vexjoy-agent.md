# notque/vexjoy-agent

⭐ 454 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/notque/vexjoy-agent) · [官网](https://vexjoy.com) · 个人维护

**为 AI 编码 CLI 提供技能路由、验证门与安全钩子的工具包**

面向 AI 编码 CLI 的工具包：通过 /do 路由器将自然语言请求分类并分发到 43 个技能与 26 条流水线，配套 49 个钩子与 187 个脚本；/d 选项引入 Jev 做意图对齐校验，/prompt 将模糊请求编译为 5 行任务契约。安装器将技能、钩子写入各 CLI 的配置目录，并启用阻止性安全门（main/master 提交限制、PR 审查前置、CI 通过前禁止合并）。支持 Claude Code、Antigravity、Codex 等 7 个运行时。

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

- /do 路由器按任务规模选择执行模式（主线程或子代理分发）
- /d 经 TypeSafe Jev 做独立意图对齐校验并产生凭证记录
- 硬性安全钩子：限制 main/master 直推、未过 CI 禁止合并
- 单一 AGENTS.md 作为规则文件，7 个运行时分层级支持

## 适用场景

- 让 AI 编码助手按流程执行调试、测试与 PR 审查任务
- 阻止 AI 编码代理直接推送 main 分支或绕过验证
- 为模糊需求生成任务契约后再交给代理执行
- 跨 Claude Code、Codex 等多个 CLI 共享同一套技能目录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: AI coding CLIs fail in three predictable ways when left on autopilot: they ignore passive skill catalogs, cut verifi
> L9: 43 skills, 26 pipelines, 49 hooks, 187 scripts. Works across Claude Code (`/do`), Antigravity CLI (`/do`), Codex (`$
> L30: You do not need to memorize skill names or slash commands. `/do` reads the live catalog, loads the matching skills 

## 星数曲线

```mermaid
xychart-beta
    title "notque/vexjoy-agent 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 450 --> 455
    line [451, 452, 453, 454, 454]
```

2026-11-18 451 → 2026-12-17 454（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `00c56acc6bbd` · [字段定义](../../DATASET.md)*
