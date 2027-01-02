# fitchmultz/pi-posthorse

⭐ 327 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/fitchmultz/pi-posthorse) · 个人维护

**为 Pi 编码 agent 跨上下文窗口延续长任务**

一个 Pi 扩展：当长任务填满 Pi 的上下文窗口时，自动或经 /rollover 命令开启新窗口，保留近期消息与任务笔记，并使完整会话记录（含工具结果与图片）可通过查询恢复，而非依赖模型摘要。需 Pi 1.9.0+ 或 Fitch Pi、Node.js 26.13.1+，经 npm 包安装；另有 Durable 扩展入口与 Roam 插件（Pi 1.12.0+）。注意：仅一个 compaction 扩展可用，上下文过小时回退 Pi 原生 compaction；macOS/Linux 经测试，Windows/Termux 为尽力支持。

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

- 自动 rollover：保留近期消息与此前输入/工具结果简录，无需用户操作
- 完整历史可检索查询（错误、决策、截图），笔记明文存于 .pi/notes/
- /rollover 本身不调用模型；/new-context 可带 handoff 清空历史
- 提供 Worker-safe Durable 扩展入口与带版本的能力契约

## 适用场景

- 跨多次上下文窗口的长时间调试会话保持任务连续
- 让 agent 通过任务笔记与历史检索接续此前排查进度
- 在 linked worktree 间共享任务笔记

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: When a long task fills Pi’s context window, Posthorse starts a fresh window with recent messages and pointers to tas
> L9: For the coding agent, use official Pi or Fitch Pi 1.9.0 or later on Node.js 26.13.1+. Node.js 24 installs are allowe
> L16: `pi-posthorse` also ships a Worker-safe Pi Durable extension entrypoint (`pi-posthorse/durable`), a versioned peer 

## 星数曲线

```mermaid
xychart-beta
    title "fitchmultz/pi-posthorse 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 286 --> 331
    line [289, 295, 297, 298, 297, 319, 320, 322, 323, 326, 327, 328, 328]
```

2026-12-04 289 → 2027-01-02 328（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0c7f3be9fc30` · [字段定义](../../DATASET.md)*
