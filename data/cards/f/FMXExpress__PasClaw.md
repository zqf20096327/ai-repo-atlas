# FMXExpress/PasClaw

⭐ 78 · Pascal · MIT · 推送 2026-12-30 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护 · 中文 README

**Object Pascal 编写的个人 AI agent 运行时：CLI 助手+网关+工具调用**

由 Delphi Object Pascal 实现的个人 AI agent，picoclaw 的 Delphi/FPC 移植。提供命令行助手、工具调用、MCP 集成、HTTP 网关、OpenAI 兼容 API、内嵌 Web UI、定时任务、技能系统与频道集成（Discord/Slack/Teams/LINE/WhatsApp）。内置约 26 个 provider 目录、fallback 链与可选 auto-router，提供沙箱文件、shell、网页搜索/抓取、记忆检索、子 agent 等工具。可经 Docker 运行或编译为约 4–5 MB 的原生二进制，另提供 DOS 与 Windows XP 构建。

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

- 约 26 条 provider 目录，覆盖三大协议族并支持 SSE 流式
- fallback 链与 per-model fallback，429/5xx/网络错误时按序切换
- 内置工具表：沙箱文件操作、shell、6 种搜索源、SQLite FTS5+本地向量混合记忆检索、MCP 桥接、子 agent 扇出
- 多形态构建：Docker 镜像、~4–5 MB 原生二进制、DOS 与 Windows XP 版本

## 适用场景

- 在终端通过命令行助手与模型对话并执行文件/shell 任务
- 自托管 HTTP 网关，以 OpenAI 兼容 API 暴露本地 agent 能力
- 在 DOS/Windows XP 等旧平台上运行 agent（经 COM1 桥接）
- 配置多 provider fallback 与 auto-router 控制成本

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L65: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-30", "2026-12-31"]
    y-axis "stars" 69 --> 79
    line [70, 71, 72, 73, 74, 78, 78]
```

2026-12-02 70 → 2026-12-31 78（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `73b65bf05136` · [字段定义](../../DATASET.md)*
