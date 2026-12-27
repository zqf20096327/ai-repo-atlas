# FMXExpress/PasClaw

⭐ 74 · Pascal · MIT · 推送 2026-12-24 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**Object Pascal 编写的轻量个人 AI agent，含 CLI/网关/工具调用**

用 Delphi Object Pascal 编写的个人 AI agent，提供命令行助手、工具调用、MCP 集成、HTTP 网关、OpenAI 兼容 API、内嵌 Web UI、定时任务、skills 与频道集成。内置文件读写、shell 执行、网页搜索、记忆检索等工具，支持约 26 项 provider 目录与回退链。原生二进制约 4-5 MB，仅依赖 SQLite 库与 OpenSSL；也提供 Docker 镜像与 DOS/Windows XP 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置工具表覆盖文件、shell、web_search/web_fetch、记忆/会话检索等
- 约 26 项 LLM provider 目录，含回退链与可选自动路由
- 支持 MCP 集成、子代理、定时任务与频道发送
- 提供 Docker 镜像、原生二进制、DOS 与 Windows XP 构建

## 适用场景

- 在命令行/浏览器中与本地配置的 agent 对话并执行文件、shell 任务
- 通过 MCP 与 skills 扩展 agent 可用工具
- 为嵌入式调用方提供 OpenAI 兼容 API 网关
- 在老旧系统（DOS/XP）环境经桥接调用模型

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L65: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-27"]
    y-axis "stars" 68 --> 75
    line [69, 70, 71, 72, 73, 74, 74]
```

2026-11-28 69 → 2026-12-27 74（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0113fec29c87` · [字段定义](../../DATASET.md)*
