# dotdevdotdev/agentwire-dev

⭐ 23 · Python · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/dotdevdotdev/agentwire-dev) · [官网](https://agentwire.dev) · 个人维护

**自托管键盘驱动的多 Claude Code agent 编排驾驶舱**

以 tmux 会话为基础，把多个 Claude Code agent 会话装进一个网页门户：每个会话是一个可拖拽窗口，支持命令面板、git worktree 隔离并行工作、定时任务（带校验门、草稿 PR）、Council 多会话商议、语音输入与神经 TTS 输出（默认 Kokoro-82M，CPU 运行）。通过 uv tool install 以 Python CLI 形式分发，需 Python 3.10+、tmux 与 Claude Code；门户默认绑定 loopback，LAN 访问需证书与 bearer token。README 声明无遥测、API key 不出本机，并明确自己不是权限防护层（默认 bypass posture）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 会话一个窗口，F3 拼贴、Tab 切换、Cmd/Ctrl+K 命令面板
- Scheduler 定时任务带校验门，产出草稿 PR 而非直接提交 main
- 语音两层：默认 Chrome 语音识别 + Kokoro-82M CPU TTS，可自建 HTTP shim 接 whisper.cpp 等
- 支持 worktree 隔离、orchestrator/worker 角色模式与远程 SSH 机器会话

## 适用场景

- 同时管理多个项目上的多个 Claude Code agent 会话
- 把研究、测试、文档巡检等重复任务挂到定时调度自动跑
- 通过手机或平板在局域网内查看并操控 agent 会话
- 不开屏幕时用语音驱动 agent 并听取口头摘要

## 场景标签

`编码 Agent` `语音合成` · 领域:编码与开发

## 证据(README 行号)

> L3:  A self-hosted, keyboard-driven cockpit for running a whole fleet of Claude Code agents at once.
> L45: You → AgentWire Portal → tmux sessions → a fleet of Claude Code agents
> L171: AgentWire is not a guard. Sessions default to the `bypass` posture

## 星数曲线

```mermaid
xychart-beta
    title "dotdevdotdev/agentwire-dev 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-24 23 → 2026-12-23 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6d40e8ab079e` · [字段定义](../../DATASET.md)*
