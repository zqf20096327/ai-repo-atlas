# Kernel-Hunter/mudroom

⭐ 26 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Kernel-Hunter/mudroom) · [官网](https://kernel-hunter.github.io/mudroom/) · 个人维护

**在沙盒克隆中运行编码 agent，并按 PR 方式审查其改动**

Mudroom 将 Claude Code、Codex、Gemini CLI、opencode、Aider 等编码 agent 运行在项目副本上：macOS 用 Apple container 启动的 Linux micro-VM，每会话一个 VM；Linux/Windows/Intel Mac 的 CLI 用 Docker 或 Podman。网络默认锁定，仅经本机代理放行 agent 的 API 主机与自加主机，并记录每条连接；.env、SSH 密钥等默认排除在副本外。agent 结束后按文件或 hunk 勾选应用改动，可撤销，并提供每 5 分钟快照的时间线回看。自述为早期原型，可能存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 在 copy-on-write 克隆中工作，项目目录不挂载，应用前不动原文件
- 每会话独立 VM，网络默认锁定并提供连接日志与逐主机放行
- 按文件/hunk 勾选式审查，支持一步撤销与 5 分钟间隔快照回看
- 五个预设 agent 加任意命令，支持 Claude/ChatGPT/Google 登录、API key 或本地模型

## 适用场景

- 让编码 agent 在隔离沙盒里改代码，避免直接动我的项目目录
- 限制 agent 的网络出口，只放行它需要的 API 主机
- 像审 PR 一样逐文件、逐 hunk 挑选采纳 agent 的改动
- 在本地运行 agent 沙盒而不是用云服务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: **Mudroom** runs coding agents like Claude Code, Codex, Gemini CLI, opencode
> L15: and Aider (or any command) on a clone of your project, inside a Linux
> L18: files, some hunks or none, and undo any apply later. It's a free, local

## 星数曲线

```mermaid
xychart-beta
    title "Kernel-Hunter/mudroom 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-14", "2026-12-16", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-27 22 → 2026-12-26 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `7928ee2ac8c8` · [字段定义](../../DATASET.md)*
