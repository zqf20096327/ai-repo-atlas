# radekwojpl2/session-observer

⭐ 21 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/radekwojpl2/session-observer) · [官网](http://session-observer.ai/) · 个人维护

**为 AI 编码 agent 提供本地实时仪表盘监控**

一个本地运行的仪表盘，聚合观察 Claude Code、Codex、OpenCode、pi 和 omp 五种编码 agent 的会话：实时展示提示词、工具调用、模型步骤、子代理、上下文占用与失败情况，提供会话对比、按模型/项目统计费用与 token、Analyze 视图让 agent 复盘会话并生成报告。通过 npx 安装为各 agent 的插件/钩子，数据仅存于本机，服务器只监听 127.0.0.1。需要 Node.js 18+，界面支持 10 种语言。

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

- 一个仪表盘同时观察 5 种编码 agent 的会话与工具调用
- 按天/agent/模型/项目统计费用与 token 用量
- Route 视图追踪一次回合中的工具调用与并行子代理
- 数据仅存本地，服务器只监听 127.0.0.1

## 适用场景

- 监控长时间运行的编码 agent 任务并及时响应权限请求
- 对比不同模型或多个会话的表现与费用
- 分析会话上下文占用以优化提示与工具使用

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: **One local dashboard for Claude Code, Codex, OpenCode, pi and omp.** Follow prompts, tool calls, model steps, subag
> L83: - **Analyze**: an agent reviews a session and sends back a report

## 星数曲线

```mermaid
xychart-beta
    title "radekwojpl2/session-observer 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-20"]
    y-axis "stars" 3 --> 22
    line [4, 5, 6, 7, 9, 11, 13, 14, 18, 19, 20, 21, 21]
```

2026-11-21 4 → 2026-12-20 21（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ff4ecb402694` · [字段定义](../../DATASET.md)*
