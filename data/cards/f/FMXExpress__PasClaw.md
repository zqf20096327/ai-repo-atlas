# FMXExpress/PasClaw

⭐ 70 · Pascal · MIT · 推送 2026-12-02 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护 · 中文 README

**Pascal 编写的轻量个人 AI agent 框架，含 CLI、网关与 MCP**

用 Object Pascal 实现的个人 AI agent，提供命令行助手、工具调用、MCP 客户端与服务端、HTTP 网关、OpenAI 兼容 API、内嵌 Web UI、定时任务、技能与频道集成。内置约 26 个 provider 目录、fallback 链与可选自动路由；提供 Docker 镜像运行，原生方式编译出约 4-5 MB 的单二进制，运行依赖 libsqlite3 与 OpenSSL，并可在 DOS 与 Windows XP 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 26 项 provider 目录，覆盖三大协议族并支持 SSE 流式
- fallback 链与按模型回退、可调权重的结构化自动路由
- 20+ 内置工具，含混合向量记忆检索与多子代理派发
- 同时充当 MCP 客户端与 MCP 服务端，支持 ACP 接入 Zed/JetBrains

## 适用场景

- 在终端里与带工具调用能力的 AI 助手对话处理任务
- 为 Delphi/FPC 项目嵌入 OpenAI 兼容的 agent 网关
- 让旧系统（DOS/Windows XP）通过桥接调用现代模型
- 通过 MCP 把记忆与知识库检索暴露给其他 agent 客户端

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L54: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate
> L91: **MCP** — both transports. Stdio MCP via spawned subprocess + JSON-RPC over pipes, and Streamable HTTP MCP (handles

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-03"]
    y-axis "stars" 63 --> 71
    line [64, 65, 64, 67, 68, 69, 70, 70]
```

2026-10-31 64 → 2026-12-03 70（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8a71a38d4325` · [字段定义](../../DATASET.md)*
