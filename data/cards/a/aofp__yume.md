# aofp/yume

⭐ 155 · HTML · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/aofp/yume) · [官网](https://aofp.github.io/yume/) · 组织维护

**多 agent CLI 的桌面工作台：并排管理 Claude Code 等会话**

基于 Tauri + React 的桌面应用，在同一工作区内运行 Claude Code、Codex、Gemini CLI、Kiro CLI：支持会话分窗排列、Git worktree 并行改动、查看 agent 的工具调用与内联 diff、后台任务（/schedule 与 /loop）、上下文与用量统计，以及按 lo/med/high 路由自动选模型。提供 macOS/Windows/Linux 安装包（x64 与 ARM64），模型访问由用户自己的 provider 账号提供；免费版限制两标签两窗格，Pro 版（$4/月或 $49 终身）扩展容量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个桌面工作区并排运行 Claude Code、Codex、Gemini CLI、Kiro CLI
- lo/med/high 模型路由：按回合自动选择模型与思考强度
- 流式回复、thinking、分组工具调用、内联 diff 的逐回合检视
- 后台 agent 与 /schedule、/loop 定时检查，重启后可恢复会话

## 适用场景

- 同时推进多个编码 agent 会话并互相对照改动
- 在宽屏上用六个窗格并行管理不同项目的 agent
- 按项目统计各模型的用量与剩余上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Run **Claude Code, Codex, Gemini CLI, and Kiro CLI** in one desktop workspace. Put related sessions side by side, in
> L30: 2. Install and sign in to a supported provider CLI. Check its detected path in **Settings → Providers**.

## 星数曲线

```mermaid
xychart-beta
    title "aofp/yume 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-15", "2026-12-07"]
    y-axis "stars" 149 --> 156
    line [150, 153, 154, 155, 155]
```

2026-11-07 150 → 2026-12-07 155（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `eab9d8606ae4` · [字段定义](../../DATASET.md)*
