# radekwojpl2/session-observer

⭐ 24 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/radekwojpl2/session-observer) · [官网](http://session-observer.ai/) · 个人维护

**本地仪表盘：实时观察多个 AI 编码代理的会话与调用**

以 npm 包分发、npx 安装的本地 Web 仪表盘，接入 Claude Code、Codex、OpenCode、pi、omp 等编码代理，记录并展示每个会话的提示、工具调用、模型步骤、子代理、上下文占用与失败，覆盖会话对比、成本/token 统计、diff 查看等视图；数据仅存于本机 ~/.claude/session-observer，服务器仅监听 127.0.0.1。需 Node.js 18+ 与至少一个被代理；Analyze 视图与可选的模型摘要功能会把会话内容发给用户选定的模型。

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

- 一个仪表盘同时接入 Claude Code、Codex、OpenCode、pi、omp 五个代理
- 逐回合展示提示、思考、工具调用、并行子代理与上下文占用
- 按模型 API 价格估算每个会话/每天的成本与 token 用量，价格可经 prices.json 自定义
- 本地运行：数据存于 ~/.claude/session-observer，服务器仅绑定 127.0.0.1，支持 10 种界面语言

## 适用场景

- 长时间运行代理任务时查看进度、上下文与失败点
- 按项目/模型/天统计编码代理的成本与 token 消耗
- 最多三个会话并排比较，对比模型表现
- 审查会话产生的提交与未提交文件 diff

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: **One local dashboard for Claude Code, Codex, OpenCode, pi and omp.** Follow prompts, tool calls, model steps, subag
> L84: - **Analyze**: an agent reviews a session and sends back a report
> L86: - Local only: data stays in `~/.claude/session-observer`

## 星数曲线

```mermaid
xychart-beta
    title "radekwojpl2/session-observer 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4 --> 25
    line [5, 6, 7, 9, 11, 13, 14, 18, 19, 20, 21, 22, 23, 24, 24]
```

2026-11-25 5 → 2026-12-24 24（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `31e2cbdda4f0` · [字段定义](../../DATASET.md)*
