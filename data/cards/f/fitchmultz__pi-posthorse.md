# fitchmultz/pi-posthorse

⭐ 326 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/fitchmultz/pi-posthorse) · 个人维护

**Pi 编码代理的上下文窗口滚动延续扩展**

Posthorse 是 Pi 的一个扩展：当长任务填满 Pi 的上下文窗口时，它在新窗口中保留最近消息、任务笔记指针与完整会话转录，代理可按需检索原始对话（含工具结果与图片），而非依赖模型摘要。提供自动滚动、/rollover 与 /new-context 命令，滚动操作本身不调用模型。复用 Pi 的压缩设置，要求同一时刻仅启用一个压缩扩展；macOS 与 Linux 经过测试，Windows 与 Android/Termux 为尽力支持。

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

- 自动滚动：保留尽量多的最近消息加早期输入与工具结果的简短记录
- 任务笔记与完整会话转录可检索（含错误、决策、截图）
- /rollover 滚动本身不产生模型调用
- 通过 pi install npm 安装，含 AGENTS.md 供代理查阅架构

## 适用场景

- 长调试会话中保存失败测试、已排除项与下一步计划并跨窗口继续
- 在新上下文窗口中检索原始历史里的错误或决策记录
- 替代摘要式压缩，保留原始对话可查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: When a long task fills Pi’s context window, Posthorse starts a fresh window with recent messages and pointers to tas
> L12: pi install npm:pi-posthorse

## 星数曲线

```mermaid
xychart-beta
    title "fitchmultz/pi-posthorse 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-27"]
    y-axis "stars" 285 --> 326
    line [288, 289, 295, 297, 298, 297, 319, 320, 322, 323, 323]
```

2026-11-28 288 → 2026-12-27 323（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3779f50950ae` · [字段定义](../../DATASET.md)*
