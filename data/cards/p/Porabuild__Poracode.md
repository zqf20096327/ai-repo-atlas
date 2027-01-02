# Porabuild/Poracode

⭐ 132 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Porabuild/Poracode) · [官网](https://poracode.com) · 组织维护

**多 AI 编码 agent 的统一桌面窗口：并排运行与编排**

一个桌面应用，把多个 AI 编码 agent 放进同一窗口并排运行：支持 Claude、Codex、OpenCode、Gemini、Copilot 等十余个 agent 及 ACP 注册表中的任意 agent，可混合 TUI/GUI 线程、自由分屏布局。内置 MCP 服务器让 agent 互相调用并操控应用（建线程、管理 Git worktree、开 PR、定时任务）；支持一个 agent 委派另一个（Crossagents）、多 agent 并行实验与 AI 评判、本地 Whisper 语音输入、会话持久化、远程访问与独立服务器部署。用户自带各 agent 的订阅与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一窗口并排运行多个编码 agent，支持 ACP 注册表任意 agent
- 内置 MCP 服务器，agent 可编排彼此与应用功能（worktree、PR、定时任务）
- Crossagents 跨 agent 委派与并行实验（AI 评判择优合并）
- 本地 Whisper 语音输入、会话持久化、独立服务器与 SSH 远程机支持

## 适用场景

- 同时使用多个 AI 编码 agent 时统一管理会话与上下文
- 让多个 agent 并行实现同一任务后择优合并
- 通过手机/浏览器远程查看与驱动桌面上的 agent 线程

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One window for all your AI coding agents.
> L20: If you use more than one AI coding agent, you know the pain: separate terminals, separate apps, no shared context. 
> L116: Install and run any agent from the Agent Client Protocol registry directly from settings.

## 星数曲线

```mermaid
xychart-beta
    title "Porabuild/Poracode 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-12-13", "2026-12-18", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 123 --> 133
    line [124, 125, 126, 127, 128, 129, 130, 131, 132, 132]
```

2026-11-23 124 → 2027-01-02 132（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ce9f62f57ffa` · [字段定义](../../DATASET.md)*
