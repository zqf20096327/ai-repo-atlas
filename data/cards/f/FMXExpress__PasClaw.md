# FMXExpress/PasClaw

⭐ 73 · Pascal · MIT · 推送 2026-12-18 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**面向 Pascal 开发者的轻量命令行 AI Agent 框架**

以 Object Pascal 编写的个人 AI Agent，提供命令行助手、HTTP 网关与嵌入式 Web UI。内置工具调用（文件读写、shell、网页检索、记忆/会话搜索）、MCP 客户端与服务器双角色、定时任务、技能系统、子代理分发与 ACP 编辑器接入。运行时依赖仅 SQLite 库与 OpenSSL，单二进制约 4–5 MB；支持 Docker 运行，并可构建至 MS-DOS 与 Windows XP 等旧平台。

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

- 内置 20+ 工具：沙盒文件访问、shell、6 种网页搜索、FTS5+向量混合记忆检索
- MCP 客户端（Stdio/Streamable HTTP）与 MCP 服务器双角色，支持渐进式工具披露
- 回退链与按模型回退、可选的确定性自动路由到低价模型
- 通过 ACP 协议接入 Zed、JetBrains IDE 的 agent 面板

## 适用场景

- 在 Delphi/FPC 项目中嵌入本地命令行 AI 助手
- 通过 HTTP 网关与 Web UI 在浏览器中配置使用 Agent
- 在旧平台（DOS、Windows XP）上运行 AI 代理

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L54: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate
> L72: |`memory_search`|SQLite FTS5 BM25 over `workspace/memory/*.md` and `MEMORY.md` (including `fetched-*.md` written by

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 66 --> 74
    line [67, 68, 69, 70, 71, 72, 73, 73]
```

2026-11-19 67 → 2026-12-18 73（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `45e0df50f0b6` · [字段定义](../../DATASET.md)*
