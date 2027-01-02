# CoderLuii/HolyCode

⭐ 97 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/CoderLuii/HolyCode) · [官网](https://holycode.cloud) · 个人维护

**给开发者的容器化 OpenCode AI 编码工作站，开箱即用**

将 OpenCode（AI 编码代理）打包进容器的发行版本：预装 50+ 开发工具、两个语言运行时、沙箱化无头浏览器（Chromium+Xvfb），配置、会话、MCP 与插件状态通过 bind mount 持久化，跨机器迁移后可直接恢复。支持通过 API key 或环境变量接入多家模型提供商，可选启用 Claude 订阅认证插件与 Paperclip agent 看板（端口 3100）。提供 AMD64/ARM64 镜像、docker compose 启动、Podman 指南与托管版 HolyCode Cloud。要求已安装 Docker 或 Podman。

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

- 单容器预装 50+ 开发工具与无头浏览器栈
- bind mount 实现配置/会话/插件状态持久化
- 通过环境变量接入多家模型提供商，含本地 Ollama
- 可选 Paperclip agent 看板与多 agent 管理 UI

## 适用场景

- 在服务器上部署一个可随时迁移的 AI 编码环境
- 用容器统一管理 OpenCode 及其工具链配置
- 通过 Paperclip 看板管理多个 agent worker
- 在多台机器间保持开发环境一致

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: OpenCode running in a container with everything already installed. 50+ dev tools, 10+ AI providers, a sandboxed hea
> L49: It wraps OpenCode, an AI coding agent with a built-in web UI. All your settings, sessions, MCP configs, plugins, an
> L51: It's the same idea as HolyClaude but wrapping OpenCode instead of Claude Code. And here's the thing: OpenCode isn't

## 星数曲线

```mermaid
xychart-beta
    title "CoderLuii/HolyCode 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-27", "2027-01-02"]
    y-axis "stars" 90 --> 98
    line [91, 92, 93, 95, 96, 97, 97]
```

2026-12-04 91 → 2027-01-02 97（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `d10c91d0d89e` · [字段定义](../../DATASET.md)*
