# Sma1lboy/rove

⭐ 204 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Sma1lboy/rove) · [官网](https://rove.run) · 个人维护

**在一个终端工作区并排运行多个编程 agent CLI**

Rove 是面向终端的 agentic 开发环境：把任务分派给 Claude Code、Codex、Copilot 等 agent CLI，每个任务在独立的 git worktree 与分支中运行，断开后 agent 仍在主机继续执行并可在终端/浏览器/桌面应用/手机重新接入。要求用户 PATH 中已有至少一个 agent CLI；支持 agent 间通过 `rove api` 互派任务、定时/CI 触发的例程、Kanban 看板（mod 安装）、SSH 多机注册、WeChat/Lark 收发消息。安装依赖 Bun ≥ 1.3.11，原生 Windows 额外需要 Node.js 与 Git Bash。MIT 许可。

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

- 一个 agent 可将任务拆分并交给其他 agent CLI，结果回传到对应标签页
- 每任务独立 git worktree 与分支，会话可在终端退出/SSH 断开后继续
- 同一会话可在 TUI、浏览器（rove --web）、桌面应用与手机 QR 扫码查看
- Mods 机制（rove-mod.toml）可扩展面板、命令与引擎，支持 npm/bun/npx 安装

## 适用场景

- 一个 agent 用量耗尽时把任务切给另一个 agent 继续同一分支
- 并行跑重构、修 bug、代码审查等多个任务互不覆盖文件
- 从手机或聊天应用查看并回复正在运行的编码 agent
- 用 Rove API 把任务编排接入脚本或让 agent 驱动任务循环

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Rove: one workspace for every coding agent. One agent splits a job and hands the parts to Claude Code, Codex, Antig
> L37:  Any agent CLI. Pick one per task. Built in: Claude Code, Codex, GitHub Copilot, Kimi Code, Pi, OMP, IBM Bob. From 

## 星数曲线

```mermaid
xychart-beta
    title "Sma1lboy/rove 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 187 --> 205
    line [188, 189, 190, 192, 193, 194, 195, 196, 198, 199, 200, 201, 200, 203, 202, 203, 204, 204]
```

2026-11-22 188 → 2026-12-21 204（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8da64fc86b45` · [字段定义](../../DATASET.md)*
