# FMXExpress/PasClaw

⭐ 73 · Pascal · MIT · 推送 2026-12-19 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**Object Pascal 编写的轻量级个人 AI Agent 框架（Delphi/FPC）**

用 Delphi Object Pascal 实现的个人 AI Agent，为 picoclaw 的移植，提供命令行助手、工具调用、MCP 客户端与服务端、HTTP 网关、OpenAI 兼容 API、内嵌 Web UI、定时任务、技能系统与频道集成。内置约 26 个 provider 目录与 fallback 链、自动路由、沙箱文件系统/Shell 工具、BM25+本地向量混合记忆检索和子 Agent 派生；原生构建仅依赖 SQLite 库与 OpenSSL，亦可经 Docker 运行，并可跑在 DOS 与 Windows XP 上。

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

- 约 26 项 LLM provider 目录，三协议族流式 SSE 输出
- fallback 链与逐模型 fallback（429/5xx/网络错误时切换）
- MCP 双向支持：客户端（stdio+HTTP）与服务端，含渐进式工具披露
- 本地混合记忆检索：SQLite FTS5 BM25 + MiniLM 向量融合

## 适用场景

- 在终端/编辑器（Zed、JetBrains ACP）中运行个人 AI 助手
- 通过 OpenAI 兼容网关统一接入多家模型服务
- 为 Delphi/FPC 项目嵌入 Agent 能力
- 在老旧系统（DOS、Windows XP）上调用现代 LLM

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
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-20"]
    y-axis "stars" 66 --> 74
    line [67, 68, 69, 70, 71, 72, 73, 73]
```

2026-11-21 67 → 2026-12-20 73（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d654e9031bb2` · [字段定义](../../DATASET.md)*
