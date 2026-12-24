# FMXExpress/PasClaw

⭐ 74 · Pascal · MIT · 推送 2026-12-24 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**Pascal 编写的轻量个人 AI agent 框架，命令行+网关+工具调用**

以 Object Pascal 编写的个人 AI agent，主程序为单个约 4–5 MB 二进制。提供命令行助手、HTTP 网关与内置 web UI（聊天、工作流编辑器、web 桌面等标签页）、约 26 项 LLM 提供商目录、回退链、内置工具集（文件读写、shell、网页搜索/抓取、记忆检索、MCP 桥接、子代理等）、定时任务、技能系统与 Discord/Slack 等频道集成。支持 Docker 运行、FPC/Delphi 源码构建，另有 DOS 与 Windows XP 构建。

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

- 约 26 项提供商目录，覆盖三大协议族，SSE 流式输出
- 内置工具集：沙盒文件系统、shell、web_search/fetch、SQLite FTS5+本地向量混合记忆检索
- 回退链与可选自动路由，将简单轮次分流到更便宜模型
- MCP 集成、子代理扇出、定时任务与频道消息推送

## 适用场景

- 在命令行或浏览器里运行带工具调用的个人 AI 助手
- 接入多家 LLM 提供商并配置故障回退与自动路由
- 通过 MCP 服务器扩展 agent 可用工具
- 让 agent 通过 Discord/Slack 等渠道发送进度通知

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L65: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-24"]
    y-axis "stars" 67 --> 75
    line [68, 69, 70, 71, 72, 73, 74, 74]
```

2026-11-25 68 → 2026-12-24 74（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9ddf3ba6e3f4` · [字段定义](../../DATASET.md)*
