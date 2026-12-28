# xiaoran7/Osmat

⭐ 4 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/xiaoran7/Osmat) · 个人维护 · 中文 README

**在自有安卓/Windows/Web 设备上自托管运行的 AI agent 工作区**

Osmat 是一个自托管的开源 AI agent 平台，提供原生 Android 应用、Windows 桌面应用和 Web 工作区三种形态。它内置可配置的 agent 运行框架（模型主导循环、按需工具发现、守卫执行、多 agent DAG 编排），支持 Android 手机上的 phone-use agent（读屏、操作应用、执行许可的 shell 命令，借助 Shizuku 与内嵌 Termux），并可连接 AgentHub 工作站远程跟进 Codex/Claude Code 编码会话。模型服务需用户自行配置 API 端点与凭据，本机会话数据存储在各宿主上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Android phone-use agent：读屏、操作应用、执行许可 shell 命令（Shizuku + Termux）
- 可配置 agent harness：模型主导循环、守卫执行、多 agent DAG 编排
- 通过 AgentHub 网关远程跟进 Codex/Claude Code 编码会话并发送后续请求
- 自带工作区能力：文件、shell 工具、memory、skills、上下文检查点

## 适用场景

- 在安卓手机上自动化操作应用并执行受权限控制的命令
- 用手机远程跟进电脑上运行的编码 agent 会话
- 在自有设备上搭建不依赖托管网关的 agent 工作区
- 为桌面工作流配置守卫执行或多 agent 编排

## 场景标签

`GUI 自动化` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run an AI agent on your own devices, automate Android apps and continue coding sessions on your computer from your p
> L11: - **Android phone-use agent:** use a configured model to read the screen, work with apps and run permitted shell co
> L14: - **Configurable agent harness:** start with a Pi-inspired model-led loop and on-demand tool discovery. Desktop wor

## 星数曲线

```mermaid
xychart-beta
    title "xiaoran7/Osmat 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-26 4 → 2026-12-28 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `2df80fcbe5be` · [字段定义](../../DATASET.md)*
