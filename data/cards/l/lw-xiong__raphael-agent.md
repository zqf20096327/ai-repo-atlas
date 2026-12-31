# lw-xiong/raphael-agent

⭐ 4 · MIT · 推送 2026-12-28 · [GitHub](https://github.com/lw-xiong/raphael-agent) · 个人维护 · 中文 README

**本地运行的开源 AI agent 框架：70+ 工具、记忆与自治分级**

由 Hermes agent（Nous Research）衍生而来的个人 AI agent 框架，以 CLI/TUI 为主要入口，另有 Electron 桌面应用、web dashboard、编辑器 ACP 接入与 26 个消息平台网关。核心机制包括 70+ 内置工具（终端 6 种执行后端、浏览器自动化、MCP 等）、确定性治理引擎对每条终端命令做可逆/发布/不可逆/拒绝分类（0-4 级自治拨盘，热路径不经 LLM）、agent 自管的记忆与技能学习（58 捆绑 + 357 可选技能），以及偏好引擎。模型可通过 raphael model 在 20+ 提供商间切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 70+ 内置工具、约 28 个工具集，终端执行支持 local/Docker/SSH/Modal/Daytona/Vercel Sandbox 后端
- 确定性治理引擎在命令运行前分类，0-4 级自治拨盘，热路径无 LLM 调用
- 58 捆绑 + 357 可选技能，兼容 agentskills.io 开放标准
- 单一网关进程接入 26 个消息平台

## 适用场景

- 在本机或 VPS 上运行个人 AI agent 处理终端与浏览器任务
- 通过 Telegram/Discord 等消息平台远程与 agent 对话
- 为训练工具调用模型批量生成轨迹数据

## 场景标签

`Agent 框架` `浏览器自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L12: **An open-source AI agent framework that runs on your own machine.** Raphael is derived from Ciel (an agent built o
> L16: Use any model you want — OpenRouter, OpenAI, Anthropic, Google, Nous Portal, your own endpoint, and 18+ others. Swi
> L22:  Acts with tools 70+ built-in tools across ~28 toolsets: terminal with 6 backends (local, Docker, SSH, Modal, Dayto

## 星数曲线

```mermaid
xychart-beta
    title "lw-xiong/raphael-agent 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `92275bb1e2c6` · [字段定义](../../DATASET.md)*
