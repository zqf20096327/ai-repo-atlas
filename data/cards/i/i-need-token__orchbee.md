# i-need-token/orchbee

⭐ 64 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/i-need-token/orchbee) · [官网](https://orchbee.com) · 个人维护 · 中文 README

**多 agent CLI 终端复用器：一个空间统一运行并编排各编码 agent**

Orchbee 是一个面向人与 AI agent 协作的共享终端环境：核心机制是 Session 多路复用，同一会话可从桌面应用、终端界面与命令行三端实时接入。它识别 30 多种 agent CLI（Claude Code、Codex、Antigravity CLI 等），每个 agent 在基于 Ghostty 的独立终端中保持原样运行，并支持 agent 相互启动子 agent 分派工作。提供 Windows/macOS/Linux 安装包、SSH 远程终端、源码变更 diff 审查与全局搜索；无遥测，npm 安装需 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 识别 30+ agent CLI，各 agent 在原终端中不变运行
- Session 后台常驻，桌面/终端/CLI 三端接入同一会话
- agent 可相互启动子 agent 并分派任务（human-on-the-loop 监督）
- 支持 SSH 远程机器上的 Workspace 与终端

## 适用场景

- 同时运行多个编码 agent 并在一个界面监督它们
- 让 agent 相互协作拆分与完成任务
- 从桌面、终端和命令行接入同一批后台 agent

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Its core is multiplexing.** A conventional terminal session ends when its window closes. An Orchbee Session persi
> L23: **This makes Orchbee a shared environment for people and agents.** Every operation available to a person is equally
> L25: Orchbee recognizes more than 30 agent CLIs, presents the status of each at a glance, and organizes work by project 

## 星数曲线

```mermaid
xychart-beta
    title "i-need-token/orchbee 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 69
    line [14, 17, 19, 20, 21, 23, 27, 28, 29, 30, 37, 42, 44, 48, 49, 52, 55, 58, 61, 63, 64]
```

2026-11-27 14 → 2026-12-26 64（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5781e64bc891` · [字段定义](../../DATASET.md)*
