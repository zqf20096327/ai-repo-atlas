# FMXExpress/PasClaw

⭐ 74 · Pascal · MIT · 推送 2026-12-24 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护 · 中文 README

**Object Pascal 编写的轻量个人 AI agent 框架（Delphi/FPC）**

以 Delphi Object Pascal 实现的命令行 AI agent，提供工具调用、MCP 集成、HTTP 网关、OpenAI 兼容 API、内嵌 Web UI、定时任务、技能系统与消息通道集成。内置沙盒文件读写、shell 执行、网络搜索/抓取、SQLite FTS5+本地向量混合记忆检索、子 agent 扇出等工具；~26 条 provider 目录覆盖三大协议族，支持回退链与可选自动路由。可经 Docker 运行，或编译为约 4–5 MB 的单二进制（依赖 SQLite 与 OpenSSL），另提供 DOS 与 Windows XP 构建。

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

- ~26 条 provider 目录，覆盖 Anthropic/OpenAI/Gemini 三协议族及 OpenAI 兼容后端，SSE 流式输出
- 内置工具集：沙盒文件操作、shell_exec、6 家搜索源、FTS5+本地 MiniLM 向量混合记忆检索
- 回退链与按模型回退、可选确定性离线自动路由到低价模型
- 单二进制约 4–5 MB，支持 Docker、DOS 与 Windows XP 构建

## 适用场景

- 在终端/浏览器中运行具备文件、shell、记忆与定时任务能力的个人 AI agent
- 通过 MCP 与 OpenAI 兼容 API 把 agent 接入自有工具链
- 用回退链与自动路由控制多 provider 调用的可用性与成本
- 在旧平台（DOS/Windows XP）或跨平台场景运行本地 agent

## 场景标签

`Agent 框架` `AI 助手` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L65: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-25"]
    y-axis "stars" 68 --> 75
    line [69, 70, 71, 72, 73, 74, 74]
```

2026-11-26 69 → 2026-12-25 74（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5367d6c67c74` · [字段定义](../../DATASET.md)*
