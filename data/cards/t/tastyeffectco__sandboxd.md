# tastyeffectco/sandboxd

⭐ 1,012 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tastyeffectco/sandboxd) · [官网](https://sandboxd.io/) · 个人维护

**自托管 Agent 平台：在本地沙箱中运行 AI Agent 并按需生成应用**

以单个 Go 程序驱动 Docker 的自托管引擎：每个 Agent 运行在独立隔离容器中，可执行定时任务、浏览网页、通过 Telegram 通知用户；内置的编码 Agent 在私有沙箱中构建应用并通过 Traefik 提供实时预览 URL。所有控制台功能均为 /v1 HTTP API，可用于搭建面向自己用户的沙箱服务。Windows/macOS 提供桌面安装器，Linux/服务器用一条安装脚本部署，依赖 Docker 与 git。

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

- 每个 Agent 与应用运行在隔离 hardened 容器，带独立文件、限制与预览链接
- 编码 Agent（OpenCode、Claude Code、Codex、Pi）执行任务时凭证经代理注入，不进入沙箱
- 支持 React/Vite、Next.js、Expo、Node/Express、FastAPI 等运行时预设
- 提供 cosign 签名验证的预构建镜像与 ./install.sh --build 源码构建路径

## 适用场景

- 在自己的服务器上运行会定时汇报的 AI Agent
- 用一句话让编码 Agent 生成网页或手机应用并实时预览
- 通过 /v1 API 为自己的用户批量提供沙箱预览环境
- 一键安装 Excalidraw 等开源应用

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L139: sandboxd is also an **engine you can build on**. Everything the console does is a
> L154: - **One Go program driving Docker,** with Traefik for links and SQLite for state:
> L36: **An AI crew that works for you: agents first, apps on demand.**

## 星数曲线

```mermaid
xychart-beta
    title "tastyeffectco/sandboxd 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-24"]
    y-axis "stars" 1000 --> 1014
    line [1001, 1002, 1003, 1004, 1005, 1006, 1005, 1007, 1011, 1010, 1011, 1012, 1013, 1012, 1012]
```

2026-11-25 1,001 → 2026-12-24 1,012（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `876ea4b20bb7` · [字段定义](../../DATASET.md)*
