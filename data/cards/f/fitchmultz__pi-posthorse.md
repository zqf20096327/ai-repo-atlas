# fitchmultz/pi-posthorse

⭐ 322 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/fitchmultz/pi-posthorse) · 个人维护

**Pi 编码代理的上下文滚动扩展：跨窗口延续长任务**

作为 Pi 编码代理的扩展包，当长任务填满上下文窗口时自动滚动到新窗口，保留近期消息并指向任务笔记与完整会话记录；与依赖模型摘要的方式不同，Pi 可回查原始对话（含工具结果和图片）。提供 /rollover 与 /new-context 命令，笔记为纯文本存于 .pi/notes/，检索内容会发送给模型提供方。支持官方 Pi 与 Fitch Pi 1.9.0+，需 Node.js 24.x/26.x 特定版本，macOS/Linux 经测试，Windows/Termux 为尽力支持。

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

- 自动 rollover：保留近期消息与早期输入/工具结果记录，无需手动操作
- 可按错误、决策或截图搜索原始历史（含工具结果与图片）
- rollover 本身不产生模型调用；可回退到 Pi 原生 compaction
- 任务笔记纯文本存储，链接 worktree 共享、fork 获私有副本

## 适用场景

- 长时间调试会话中保存已排除的假设与下一步
- 跨多个上下文窗口延续任务而不丢失工具结果
- 需要时回查原始对话中的错误信息或截图

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: When a long task fills Pi’s context window, Posthorse starts a fresh window with recent messages and pointers to tas
> L12: pi install npm:pi-posthorse
> L34: Posthorse uses Pi’s compaction settings. Keep only one compaction extension active. With too little usable context,

## 星数曲线

```mermaid
xychart-beta
    title "fitchmultz/pi-posthorse 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 285 --> 325
    line [288, 289, 288, 289, 295, 297, 298, 297, 319, 320, 322, 322]
```

2026-11-22 288 → 2026-12-21 322（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fb01d7b3bee4` · [字段定义](../../DATASET.md)*
