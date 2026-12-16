# mainplane-ai/mainplane

⭐ 1,051 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mainplane-ai/mainplane) · [官网](https://mainplane.ai) · 组织维护

**自托管 agent 编排平台：在自己的机器上运行并管理多个 AI bot**

Mainplane 是开源的 agent harness 与多机工作区：用户接入自己的 Claude（经 Claude Code）、ChatGPT（Codex）、OpenCode Go 订阅或 API key，创建在自有 Mac/Windows/Linux 机器上运行的 bot。核心机制包括：项目视图与仪表盘、编排器 bot 拆分任务并调度子 agent、手机端完整功能访问、内置 WireGuard 私有网络连接多台机器（无需 Tailscale）、跨机器共享内存与文件系统。会话与密钥留在本地，数据外发可选且默认关闭；MIT 许可，自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编排器 bot 将整个项目拆分并调度子 agent 完成
- 内置 WireGuard 私有网络连接 Mac/Windows/Linux 多机，无需 Tailscale
- agent 跨机器共享统一内存与文件
- 提供终端 TUI、Web UI 与手机端访问，安装后输出二维码链接

## 适用场景

- 把整个项目交给 bot 编排多个子 agent 协作完成
- 笔记本合上后让 agent 在远程机器上继续工作
- 从手机访问项目、agent 与仪表盘
- 复用已有的 Claude 或 ChatGPT 订阅运行多机 bot

## 场景标签

`多智能体` `编码 Agent` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Mainplane is an open source agent harness and multi-machine workspace. Bring your own Claude, Codex, or OpenCode Go
> L45: - Use Mainplane in the terminal for fine-grained control over agent sessions, like in Claude Code, Codex, or OpenCo
> L77: Claude Code and Codex are coding agents in one terminal on one machine. Mainplane is a harness for many agents acro

## 星数曲线

```mermaid
xychart-beta
    title "mainplane-ai/mainplane 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1040 --> 1047
    line [1041, 1042, 1043, 1046]
```

2026-12-10 1,041 → 2026-12-16 1,046（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a95f4230c7d6` · [字段定义](../../DATASET.md)*
