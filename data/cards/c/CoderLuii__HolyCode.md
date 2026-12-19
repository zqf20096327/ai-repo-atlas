# CoderLuii/HolyCode

⭐ 95 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/CoderLuii/HolyCode) · [官网](https://holycode.cloud) · 个人维护

**预装 OpenCode 与开发工具链的 AI 编码工作区容器镜像**

将 OpenCode（带 Web UI 的 AI 编码 agent）封装进一个 Docker 容器，开箱即含 50+ 开发工具、两种语言运行时、沙箱化 headless 浏览器栈（Chromium + Xvfb）、进程守护，以及可选的 Paperclip agent 看板（3100 端口）。所有配置、会话、MCP 设置通过 bind mount 持久化于容器外，重建或迁移后状态可恢复。支持 Claude 订阅认证插件（无需单独 API key）。提供 amd64/arm64 镜像与托管版 HolyCode Cloud；Chromium 有版本与安全加固要求。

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

- 单容器封装 OpenCode + 50+ 开发工具 + headless 浏览器栈
- bind mount 持久化设置、会话与插件，跨机器迁移状态
- 10+ AI provider 接入，含 Claude 订阅认证插件
- 可选 Paperclip agent 看板管理多 worker

## 适用场景

- 在任意机器上 docker compose up 一键恢复完整 AI 编码环境
- 通过浏览器 Web UI 使用 AI 编码 agent 写代码
- 用 Paperclip 看板管理多个 OpenCode 后台的 agent 任务
- 在 arm64 服务器上部署 AI 编码工作区

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: OpenCode running in a container with everything already installed. 50+ dev tools, 10+ AI providers, a sandboxed hea
> L49: It wraps OpenCode, an AI coding agent with a built-in web UI. All your settings, sessions, MCP configs, plugins, an
> L51: It's the same idea as HolyClaude but wrapping OpenCode instead of Claude Code. And here's the thing: OpenCode isn't

## 星数曲线

```mermaid
xychart-beta
    title "CoderLuii/HolyCode 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 87 --> 96
    line [88, 89, 90, 91, 92, 93, 95, 95]
```

2026-11-20 88 → 2026-12-19 95（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `73e95cadb78f` · [字段定义](../../DATASET.md)*
