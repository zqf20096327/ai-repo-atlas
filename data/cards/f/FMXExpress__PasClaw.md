# FMXExpress/PasClaw

⭐ 74 · Pascal · MIT · 推送 2026-12-22 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**面向 Delphi/FPC 开发者的 Object Pascal 编写 AI Agent 框架**

以 Object Pascal 编写的个人 AI Agent，为 picoclaw 的 Delphi/FPC 移植版。提供命令行助手、工具调用、MCP 客户端与服务器、HTTP 网关、OpenAI 兼容 API、嵌入式 Web UI、定时任务、技能系统与渠道集成。内置约 26 个 provider 目录与回退链、自动路由、子代理派生、本地向量+BM25 混合记忆检索。原生二进制约 4-5 MB，仅依赖 libsqlite3 与 OpenSSL；提供 Docker 镜像，可构建 MS-DOS 与 Windows XP 版本。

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

- 约 26 个 provider 目录，覆盖三大协议族并支持流式 SSE
- 回退链与按模型回退，主模型限流时切换备选
- 内置 20+ 工具：文件读写、代码补丁、web 搜索/抓取、记忆/会话检索、子代理
- MCP 双传输客户端与服务器，支持渐进式工具披露

## 适用场景

- 在终端或 Web UI 中与 AI Agent 对话并让它操作文件与 shell
- 为 Delphi/FPC 项目嵌入 OpenAI 兼容的 Agent 能力
- 通过 MCP 把记忆与知识库工具暴露给 Claude Desktop/Cursor 等客户端

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L54: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-23"]
    y-axis "stars" 67 --> 75
    line [68, 69, 70, 71, 72, 73, 74, 74]
```

2026-11-24 68 → 2026-12-23 74（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f1903d3bfb1d` · [字段定义](../../DATASET.md)*
