# radekwojpl2/session-observer

⭐ 25 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/radekwojpl2/session-observer) · [官网](http://session-observer.ai/) · 个人维护

**本地面板实时观测 Claude Code/Codex 等编码 agent 的每次调用**

面向同时使用多个 AI 编码 agent 的开发者：本地运行一个 Web 仪表盘（localhost:4777），实时跟随 prompt、工具调用、子 agent、上下文占用与失败，覆盖会话对比、费用/Token 统计、diff 变更、上下文构成等视图，并可把 agent 窗口聚焦到前台。以 npx 安装，零运行时依赖，支持本地或远程 agent，数据保留在本机 ~/.claude/session-observer，默认仅监听 127.0.0.1；可选接入本地或云端模型做会话摘要与错误解释（默认关闭）。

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

- 实时展示 prompt、工具调用、子 agent 与上下文占用
- 最多三个会话并排 Compare，按 agent/模型/项目统计费用与 Token
- Analyze 视图让所选 agent 复盘会话并返回报告
- 支持 Windows/macOS/Linux，界面含简体中文等 10 种语言

## 适用场景

- 同时运行多个编码 agent 时集中监控哪个需要我处理
- 按天/模型/项目查看 AI 编码的费用与 Token 消耗
- 并排对比不同模型或 agent 完成同类任务的会话
- 通过 diff 视图核对某个会话提交了哪些文件改动

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: **One local dashboard for Claude Code, Codex, OpenCode, pi and omp.** Follow prompts, tool calls, model steps, subag
> L20: - One or more of: Claude Code, Codex, OpenCode, pi, omp
> L89: - **Home**: what needs you, live windows of running agents, reports from agents, every session by project

## 星数曲线

```mermaid
xychart-beta
    title "radekwojpl2/session-observer 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2027-01-02"]
    y-axis "stars" 10 --> 26
    line [11, 13, 14, 18, 19, 20, 21, 22, 23, 24, 25, 25]
```

2026-12-03 11 → 2027-01-02 25（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `36dcd2838142` · [字段定义](../../DATASET.md)*
