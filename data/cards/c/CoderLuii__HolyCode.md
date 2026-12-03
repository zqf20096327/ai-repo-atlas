# CoderLuii/HolyCode

⭐ 91 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/CoderLuii/HolyCode) · [官网](https://holycode.cloud) · 个人维护

**把 OpenCode 打包成 Docker 容器的即用型 AI 编码工作站**

将 OpenCode 编码代理封装进单个容器，预装 50+ 开发工具、两个语言运行时和沙箱化 headless 浏览器（Chromium+Xvfb），通过 bind mount 持久化设置、会话与插件状态，便于跨机器迁移。支持 Claude 订阅认证插件（无需单独 API key）、可选 Paperclip agent 看板（端口 3100），提供 amd64/arm64 镜像、Linux/macOS/WSL2 平台支持及托管云服务。需 Docker 环境，浏览器组件需配合特定 seccomp 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单容器预装 50+ 开发工具与沙箱 headless 浏览器栈
- bind mount 持久化会话/配置/插件，跨机器恢复状态
- Claude 订阅认证插件，无需单独 API key
- 可选 Paperclip agent 看板，UI 管理 OpenCode worker

## 适用场景

- 换机器或重建容器后快速恢复 AI 编码环境
- 在一台服务器上跑多个 OpenCode 编码代理 worker
- 本地运行无头浏览器配合编码代理做网页自动化

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: OpenCode running in a container with everything already installed. 50+ dev tools, 10+ AI providers, a sandboxed hea
> L49: It wraps OpenCode, an AI coding agent with a built-in web UI. All your settings, sessions, MCP configs, plugins, an
> L51: It's the same idea as HolyClaude but wrapping OpenCode instead of Claude Code. And here's the thing: OpenCode isn't

## 星数曲线

```mermaid
xychart-beta
    title "CoderLuii/HolyCode 星数(近 15 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03"]
    y-axis "stars" 66 --> 93
    line [71, 72, 73, 68, 78, 82, 83, 84, 85, 86, 88, 89, 90, 91, 91]
```

2026-10-31 71 → 2026-12-03 91（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `25531ff3d16a` · [字段定义](../../DATASET.md)*
