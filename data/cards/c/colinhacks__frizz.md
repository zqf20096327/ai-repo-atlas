# colinhacks/frizz

⭐ 39 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/colinhacks/frizz) · [官网](https://www.npmjs.com/package/frizz) · 个人维护

**本地运行的浏览器端 agent 会话控制台，集中管理多个 agent CLI 线程**

Frizz 是一个运行在 localhost 的浏览器界面工具，把 Claude Code、Codex、OpenCode、Antigravity 及 ACP 类 agent CLI 的会话统一到看板上管理：线程按 Pinned/Queue/Running/Snoozed/Done 分组，agent 停下时以带选项的问题卡、待办清单形式交付决策；支持评论引用、定时唤醒、持续目标、GitHub issue/PR 转线程与 CI/PR 监听。要求 Node 22.13+ 与已有订阅或 OpenCode，纯本地运行、无账号无遥测。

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

- 浏览器看板统一管理多个 agent CLI 线程，后台进程运行、关标签页不中断
- 问题卡式交互：agent 以字母选项提问替代长文本输出
- 支持 Snooze 定时唤醒、持续 Goal 重发提示、CI/PR 状态监听自动恢复
- 纯本地运行，状态存于用户目录，支持启动前缀注入密钥或代理

## 适用场景

- 同时开多个 agent 任务时集中查看进度，不用轮询终端
- 把 GitHub issue 一键转成 agent 线程并等待 CI 结果
- 通过本地切换器管理多个 Claude Code/Codex 账号配额

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L40: Frizz is a browser tab and the agent CLIs you already pay for. It brings no model of its own, automates none of you
> L147: > No. It drives Claude Code, Codex, OpenCode, Antigravity or another ACP agent on your machine, under your own acc

## 星数曲线

```mermaid
xychart-beta
    title "colinhacks/frizz 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-17"]
    y-axis "stars" 28 --> 40
    line [29, 30, 31, 32, 33, 34, 36, 37, 39]
```

2026-11-18 29 → 2026-12-17 39（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ddff1820572b` · [字段定义](../../DATASET.md)*
