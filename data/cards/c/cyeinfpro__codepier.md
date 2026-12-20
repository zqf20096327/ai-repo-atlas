# cyeinfpro/codepier

⭐ 24 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/cyeinfpro/codepier) · 个人维护 · 中文 README

**自托管工作台：让 MCP 客户端与编程 CLI 安全操作本地开发环境**

CodePier 是自托管的 AI 开发与远程运维工作台，由 Hub（连接、权限、任务与审计）和 Agent（macOS/Windows/Linux 上执行）两部分组成。它把 ChatGPT 等 MCP 客户端、Pi/Codex/Claude Code 原生会话、开发电脑、VPS 和团队协作接入同一面板，在授权范围内读取项目、修改代码、运行测试。自身不提供模型服务，模型与费用沿用客户端原有配置；提供 Web SSH、tmux 持久会话、协作房间、微信接入与细粒度权限。Hub 通过 git clone 安装脚本部署，公网使用需自行配置 HTTPS。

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

- Hub/Agent 架构：源码留在原电脑，开发电脑无需开放公网入站端口
- MCP 接入与 Pi/Codex/Claude Code 原生 CLI 会话工作台，支持会话恢复
- Web SSH、tmux 持久会话、VPS 管理与 SFTP 发布包 SHA-256 校验
- 细粒度授权：Space/项目/工具/执行位置及 OAuth/PAT 范围

## 适用场景

- 让 ChatGPT 等 MCP 客户端安全读写本地项目并运行测试
- 通过网页统一管理多台开发电脑与 VPS 终端
- 团队通过协作房间和微信/dot 渠道分派开发任务
- 远程交办长任务并按操作编号核对执行结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: CodePier 是一个自托管的 AI 开发与远程运维工作台。将 ChatGPT 等 MCP 客户端、Pi / Codex / Claude Code 原生会话、开发电脑、VPS 和团队协作接入同一个面板，在明确授权的范围内读取项目
> L29: CodePier **不提供模型服务，也不是远程沙箱**。MCP 文件与命令工具不依赖模型 CLI；原生编程会话需要在 Agent 所在电脑安装并登录相应 CLI，模型与费用沿用原有配置。

## 星数曲线

```mermaid
xychart-beta
    title "cyeinfpro/codepier 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-03", "2026-12-20"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-21 22 → 2026-12-20 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `198c664de6e8` · [字段定义](../../DATASET.md)*
