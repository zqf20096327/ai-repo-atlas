# FMXExpress/PasClaw

⭐ 74 · Pascal · MIT · 推送 2026-12-27 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**给开发者的 Object Pascal 原生 AI Agent 运行时框架**

用 Delphi Object Pascal 编写的轻量个人 AI Agent，含命令行助手、工具调用、MCP 集成、HTTP 网关、OpenAI 兼容 API、内嵌 Web UI、定时任务、技能与多渠道消息集成。内置约 26 个 provider 目录与降级链、可选自动路由，模型可调用文件读写、shell、搜索、记忆检索、子代理等工具。可经 Docker 运行，也可编译为约 4–5 MB 无运行时依赖的单体二进制，支持 DOS 与 Windows XP 构建。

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

- 约 26 个 provider 目录：Anthropic/OpenAI/Gemini 协议及 Groq、DeepSeek、Ollama、vLLM 等兼容后端
- 内置 20+ 工具：沙箱文件读写、shell、6 家搜索、FTS5+本地向量混合记忆检索、MCP 桥接、子代理派生
- 降级链与按模型 fallback；可选离线结构评分的 auto-router 分流到廉价模型
- 单体 ~4–5 MB 原生二进制，另提供 DOS 与 Windows XP 版本

## 适用场景

- 在终端里以命令行助手形式运行带工具调用的 AI Agent
- 用 Pascal/Delphi 生态构建可扩展的 agent 应用与网关
- 通过 Web UI/桌面端以聊天和工作流方式操作 agent
- 在老旧系统（DOS、Windows XP）上通过桥接调用模型

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L65: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-29"]
    y-axis "stars" 69 --> 75
    line [70, 71, 72, 73, 74, 74]
```

2026-11-30 70 → 2026-12-29 74（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e2d2656cfbc3` · [字段定义](../../DATASET.md)*
