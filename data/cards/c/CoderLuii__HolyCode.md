# CoderLuii/HolyCode

⭐ 91 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/CoderLuii/HolyCode) · [官网](https://holycode.cloud) · 个人维护

**预装 OpenCode 与 50+ 开发工具的 AI 编码容器工作站**

将 OpenCode（AI 编码 agent）及其完整运行环境打包进一个 Docker 容器：内置 50+ 开发工具、两个语言运行时、沙箱化 headless 浏览器栈（Chromium+Xvfb）、进程守护与 bind mount 状态持久化，跨机器重建后恢复会话与配置。支持 10+ 模型提供商（可配 API key 或 Claude 订阅认证），可选启用 Paperclip agent 看板（端口 3100）管理多 agent 任务。提供 amd64/arm64 镜像、docker compose 快速启动及托管云版本。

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

- 单容器集成 OpenCode、50+ 开发工具与沙箱 headless 浏览器
- bind mount 持久化会话/配置/MCP/插件，跨机器与重建可恢复
- Claude Auth 插件复用现有 Claude Max/Pro 订阅，无需单独 API key
- 可选 Paperclip agent 看板，管理 OpenCode-backed workers

## 适用场景

- 快速在任意服务器上获得开箱即用的 AI 编码环境
- 多台机器间保持一致的开发环境与会话状态
- 通过 agent 看板并行管理多个编码任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L25: OpenCode running in a container with everything already installed. 50+ dev tools, 10+ AI providers, a sandboxed hea
> L49: It wraps OpenCode, an AI coding agent with a built-in web UI. All your settings, sessions, MCP configs, plugins, an
> L51: It's the same idea as HolyClaude but wrapping OpenCode instead of Claude Code. And here's the thing: OpenCode isn't

## 星数曲线

```mermaid
xychart-beta
    title "CoderLuii/HolyCode 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-05"]
    y-axis "stars" 66 --> 93
    line [73, 68, 78, 82, 83, 84, 85, 86, 88, 89, 90, 91, 91]
```

2026-11-02 73 → 2026-12-05 91（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `4dd7e934e4ad` · [字段定义](../../DATASET.md)*
