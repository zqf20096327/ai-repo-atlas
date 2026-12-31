# fitchmultz/pi-posthorse

⭐ 327 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/fitchmultz/pi-posthorse) · 个人维护

**Pi 编码代理的长任务上下文滚动扩展：跨窗口延续任务**

为 Pi 编码代理提供的上下文窗口管理扩展：长任务填满上下文时自动或通过 /rollover 开启新窗口，保留最近消息、任务笔记与恢复记录，用户或代理可事后检索原始会话（含工具结果与图片）而非依赖模型摘要。提供 Worker-safe Durable 入口、版本化能力契约与 Pi Roam 插件。要求 Node.js 26.13.1+ 与 Pi 1.9.0+，仅允许一个压缩扩展共存；上下文过小时回退到 Pi 原生压缩。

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

- 自动 rollover：保留可容纳的最近消息与早期输入/工具结果简录
- 任务笔记（明文 .pi/notes/）与会话全文可检索、非自动注入
- /rollover 本身不调用模型，已容纳时直接发送消息
- 同时支持官方 Pi 与 Fitch Pi 宿主

## 适用场景

- 长调试会话跨多个上下文窗口继续推进
- 在新窗口中按任务笔记恢复排障进度
- 检索早期会话中的报错、决策或截图

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: When a long task fills Pi’s context window, Posthorse starts a fresh window with recent messages and pointers to tas
> L16: `pi-posthorse` also ships a Worker-safe Pi Durable extension entrypoint (`pi-posthorse/durable`), a versioned peer 

## 星数曲线

```mermaid
xychart-beta
    title "fitchmultz/pi-posthorse 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 286 --> 330
    line [289, 295, 297, 298, 297, 319, 320, 322, 323, 326, 327, 327]
```

2026-12-02 289 → 2026-12-31 327（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a537ed28a586` · [字段定义](../../DATASET.md)*
