# Porabuild/Poracode

⭐ 128 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Porabuild/Poracode) · [官网](https://poracode.com) · 组织维护

**多 AI 编码 agent 的统一桌面窗口：并行运行与编排**

面向同时使用多个 AI 编码 agent 的开发者：把 Claude Code、Codex、OpenCode、Gemini 等十余个 agent 收进一个桌面应用，支持 TUI/GUI 混合、任意分屏布局、后台会话，并提供内置 MCP 服务器让 agent 操作线程、Git worktree、PR 与设置。其他机制包括跨 agent 委派（Crossagents）、多 agent 并行实验与 AI 评审、定时任务、技能市场、本地 Whisper 语音输入、检查点回滚、SSH 远程机器与独立服务器。无遥测默认关闭。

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

- 支持 14 个以上 AI 编码 agent 及任意 ACP registry 中的 agent，可同屏并行运行
- 内置 MCP 服务器：agent 可创建线程、管理 worktree、提交 PR、改设置
- Crossagents 跨 provider 委派与并行实验（AI judge 评选并合并结果）
- 本地 Whisper 语音输入，音频不出机器

## 适用场景

- 在多个 AI 编码 agent 之间切换开发而不开多个终端
- 同一 prompt 在多个 agent 上并行测试并比较代码结果
- 用定时任务跑夜间代码评审与依赖巡检
- 通过手机或浏览器远程跟进桌面上的 agent 线程

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One window for all your AI coding agents.
> L36: Poracode ships its own MCP servers. Point any agent at them to create and steer threads, organize projects, list an
> L116: Install and run any agent from the Agent Client Protocol registry directly from settings.

## 星数曲线

```mermaid
xychart-beta
    title "Porabuild/Poracode 星数(近 9 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-29", "2026-12-13", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 120 --> 129
    line [121, 122, 123, 124, 125, 126, 127, 128, 128]
```

2026-11-15 121 → 2026-12-25 128（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `14cedd2f8de0` · [字段定义](../../DATASET.md)*
