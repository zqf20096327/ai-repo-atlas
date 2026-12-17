# fitchmultz/pi-posthorse

⭐ 319 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/fitchmultz/pi-posthorse) · 个人维护

**让 Pi 编码 Agent 长任务跨上下文窗口持续进行的扩展**

作为 Pi 的扩展包，在长任务填满上下文窗口时自动滚动到新窗口，保留近期消息、任务笔记指针与完整会话历史供检索，避免依赖模型总结进度；支持 /new-context 手动重置、/compact 摘要回退、笔记以明文存于 .pi/notes/ 并在共享 worktree 间复用。限制：仅保留一个 compaction 扩展，极小上下文预算回退到 Pi 默认压缩；Fitch Pi 上自动滚动可能触发一次额外付费请求；macOS/Linux 经测试，Windows/Termux 为尽力支持。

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

- 自动滚动：保留安全数量的近期消息与早期输入/工具结果记录
- 可检索历史：按错误、决策、截图搜索原始对话（含工具结果与图片）
- /new-context 手动重置窗口，任务笔记与完整转录保留
- 笔记明文存储于 .pi/notes/，链接 worktree 共享、fork 私有

## 适用场景

- 长时间调试会话中保存失败测试、已排除项与下一步计划
- 上下文窗口填满后无缝延续编码任务进度
- 回查早期对话中的错误信息、决策或截图

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: When a long task fills Pi’s context window, Posthorse starts a fresh window with recent messages and pointers to tas
> L9: Use official Pi or Fitch Pi 1.9.0 or later and Node.js 24.22.3+ within 24.x or 26.13.1+. Run in your shell:
> L28: - **Automatic rollover** keeps as many recent messages as fit safely, plus a short record of earlier inputs and too

## 星数曲线

```mermaid
xychart-beta
    title "fitchmultz/pi-posthorse 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-17"]
    y-axis "stars" 285 --> 322
    line [288, 289, 288, 289, 295, 297, 298, 297, 319]
```

2026-11-18 288 → 2026-12-17 319（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `aba013cef0a7` · [字段定义](../../DATASET.md)*
