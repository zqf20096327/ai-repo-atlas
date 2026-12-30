# Loqira-Labs/agentkot

⭐ 16 · 推送 2026-12-25 · [GitHub](https://github.com/Loqira-Labs/agentkot) · [官网](https://agentkot.ai) · 个人维护

**单文件自托管的 AI agent 运行时，跨模型提供商组建 agent 团队**

KOT 是一个单可执行文件的 AI agent 工具，内置 web UI、工具集、记忆与编排机制，无需 MCP 或 skills 子系统。用户在主对话中下达任务，lead agent 将子任务分发给运行在不同提供商模型上的 helper，各 helper 拥有独立会话与上下文，结果回流主对话。支持会话中热切换模型/提供商、后台长任务监视器、项目/用户/本地三级记忆、上下文压缩，以及图像/视频/音乐/语音生成工具。README 明确声明不含沙箱、权限确认与安全隔离，建议用户自行在容器/虚拟机中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单可执行文件内置 web UI、工具、记忆与编排
- 不同 provider 的模型在主聊天中协同分工，各 helper 独立会话
- 会话中途热切换提供商与模型，历史保留无需重述
- 后台长任务监视器（最长 12 小时）与 TOML 流水线断点恢复

## 适用场景

- 用一个主对话协调多个提供商的模型分工完成编码任务
- 耗尽某个模型配额时无缝切换到另一提供商继续任务
- 后台运行构建/测试/训练任务并由 agent 自动汇报
- 在 agent 对话中直接生成图像、视频、音乐并保存到项目

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: A working agent on your own machine. One executable reads code and documents, searches the project, edits files, run
> L82: **KOT** is not a wrapper around someone else's CLI. It is the agent itself: its own runtime, its own tools, and dir
> L104: **2. Install `git` and `ripgrep`.** The agent does not run properly without them, and `kot doctor` reports them as

## 星数曲线

```mermaid
xychart-beta
    title "Loqira-Labs/agentkot 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-09", "2026-12-30"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-01 14 → 2026-12-30 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `84802cc954ea` · [字段定义](../../DATASET.md)*
