# dotdevdotdev/agentwire-dev

⭐ 23 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/dotdevdotdev/agentwire-dev) · [官网](https://agentwire.dev) · 个人维护

**自托管驾驶舱：键盘与语音统一指挥一队 Claude Code 代理**

以 tmux 与 Claude Code 为底座的自托管多代理编排工具：每个代理会话呈现为一个可拖拽窗口，支持 F3 拼贴视图、Tab 切换、Cmd/Ctrl+K 命令面板、git worktree 隔离并行工作、定时调度（门槛校验、草稿 PR）、Council 多会话合议，以及语音输入与 Kokoro-82M 神经 TTS 输出。默认绑定 loopback，提供证书与 token 的局域网/手机接入方式。运行完全在本机硬件与用户自己的 API key 上，无遥测；默认 bypass 权限姿态，需自行配置审批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多会话窗口化：F3 拼贴、Tab 循环、命令面板与快捷键
- 定时调度自主任务：门槛校验、死信投递、用量限制恢复、草稿 PR
- 语音双向：push-to-talk 输入、Kokoro-82M CPU 神经 TTS、可自托管语音 shim（含 whisper.cpp 兼容）
- git worktree 隔离并行、Council 合议、Leader/worker 编排

## 适用场景

- 同时跑多个 Claude Code 代理处理不同项目分支
- 定时无人值守任务如研究、测试、清理、文档漂移检查
- 通过手机或平板在局域网内远程查看和指挥代理会话
- 离开屏幕时用语音驱动会话并听取语音摘要

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L27:  isolate parallel work — tmux- and Claude-Code-native from the ground up.
> L45: You → AgentWire Portal → tmux sessions → a fleet of Claude Code agents

## 星数曲线

```mermaid
xychart-beta
    title "dotdevdotdev/agentwire-dev 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-28 23 → 2026-12-27 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `08387eba286b` · [字段定义](../../DATASET.md)*
