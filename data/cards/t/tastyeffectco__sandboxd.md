# tastyeffectco/sandboxd

⭐ 1,012 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/tastyeffectco/sandboxd) · [官网](https://sandboxd.io/) · 个人维护

**自托管的 AI agent 与应用构建平台，一条命令部署在自己服务器上**

以 Go 程序驱动 Docker 的自托管平台：内置一个 lead agent（Home 聊天入口）将任务分派给多个常驻 agent（Hermes、OpenClaw、OpenMausBot），agent 在各自隔离容器中运行定时任务、浏览网页、经 Telegram 通知用户，并可由编码 agent（OpenCode、Claude Code 等）在私有沙箱中生成应用，附带实时预览 URL 与可回滚的检查点。所有控制台操作均为 /v1 HTTP API，可复用为多租户沙箱引擎。默认内置免费 AI，也可接入外部模型服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 agent 运行在独立加固容器中，凭据经代理注入、不进入沙箱
- 编码 agent 按句生成 React/Vite、Next.js、Expo 等预设栈应用并给实时预览
- 全部控制台功能为 /v1 HTTP API，支持 cosign 验签镜像与从源码构建
- idle 应用休眠按需唤醒，单机可承载多个沙箱

## 适用场景

- 让常驻 agent 定时盯价、整理菜谱并经 Telegram 通知我
- 说一句话让 agent 帮我生成网页或手机 App 并在线预览
- 为我的用户搭建每用户独立的预览沙箱环境
- 在自己服务器上一键部署 Excalidraw 等开源应用

## 场景标签

`编码 Agent` `Agent 框架` `浏览器自动化` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L136: sandboxd is also an **engine you can build on**. Everything the console does is a
> L151: - **One Go program driving Docker,** with Traefik for links and SQLite for state:
> L59:     agent -- "hand off a job" --> crew["🛰️ Your agents<br/>Hermes · OpenClaw · OpenMausBot"]

## 星数曲线

```mermaid
xychart-beta
    title "tastyeffectco/sandboxd 星数(近 16 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-21"]
    y-axis "stars" 998 --> 1014
    line [999, 1001, 1002, 1003, 1004, 1005, 1006, 1005, 1007, 1011, 1010, 1011, 1012, 1013, 1012, 1012]
```

2026-11-22 999 → 2026-12-21 1,012（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `3f2684e82cd9` · [字段定义](../../DATASET.md)*
