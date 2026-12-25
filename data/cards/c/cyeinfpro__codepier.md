# cyeinfpro/codepier

⭐ 24 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/cyeinfpro/codepier) · 个人维护 · 中文 README

**自托管工作台：让 MCP 客户端与 AI CLI 安全操作本地项目与服务器**

CodePier 是自托管的 AI 开发与远程运维工作台，由 Hub（连接、权限、任务与审计）和部署在开发电脑上的 Agent 两部分组成。它把 MCP 客户端（ChatGPT、Claude 等）、原生 CLI 会话（Pi / Codex / Claude Code）、开发电脑、VPS 与团队协作房间接入同一面板，在授权范围内读取项目、修改代码、运行测试并核对回执。不提供模型服务，原生会话需在 Agent 电脑安装并登录相应 CLI；支持细粒度授权、Web SSH、tmux 持久会话与协作接入。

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

- Hub/Agent 架构：源码留在原机，开发电脑无需开放公网入站端口
- MCP 接入 ChatGPT/Gemini/Claude/Grok 客户端，支持文件读写、命令执行与差异审阅
- 网页端使用 Pi、Codex、Claude Code 原生 CLI 会话，支持断线恢复
- Web SSH 多标签终端、tmux 持久会话与 VPS 发布包 SFTP 暂存校验

## 适用场景

- 通过 ChatGPT/Claude 等 MCP 客户端远程读写本地项目并运行测试
- 集中管理多台开发电脑与 VPS 的运维终端
- 团队协作房间中分配 AI 执行任务并回传证据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: CodePier 是一个自托管的 AI 开发与远程运维工作台。将 ChatGPT 等 MCP 客户端、Pi / Codex / Claude Code 原生会话、开发电脑、VPS 和团队协作接入同一个面板，在明确授权的范围内读取项目
> L29: CodePier **不提供模型服务，也不是远程沙箱**。MCP 文件与命令工具不依赖模型 CLI；原生编程会话需要在 Agent 所在电脑安装并登录相应 CLI，模型与费用沿用原有配置。

## 星数曲线

```mermaid
xychart-beta
    title "cyeinfpro/codepier 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-25"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-26 23 → 2026-12-25 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c961739f086e` · [字段定义](../../DATASET.md)*
