# FMXExpress/PasClaw

⭐ 78 · Pascal · MIT · 推送 2027-01-01 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**Object Pascal 编写的轻量个人 AI Agent 框架（CLI/网关/工具调用）**

以 Delphi Object Pascal / FPC 实现的个人 AI Agent，受 picclaw 启发移植。核心机制包括命令行助手、工具调用（文件读写、shell、搜索、记忆、MCP 桥接）、HTTP 网关、OpenAI 兼容 API、内嵌 Web UI、定时任务、技能系统与渠道集成（Discord/Slack/Teams 等）。提供商目录约 26 项，支持降级链、按模型降级与可选的自动路由。原生二进制约 4–5 MB，除 SQLite 与 OpenSSL 外无运行时依赖；提供 Docker 镜像，并可构建 DOS 与 Windows XP 版本。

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

- 约 26 项 LLM 提供商目录，覆盖 Anthropic/OpenAI/Gemini 三类协议，支持 SSE 流式
- 内置工具集：沙盒文件操作、shell 执行、6 家搜索源、SQLite FTS5+本地向量混合记忆检索
- 多智能体：子代理 spawn、advisor 第二模型意见、多代理团队工作流编辑器
- 支持 Docker 部署及 MS-DOS / Windows XP 构建产物

## 适用场景

- 在终端里以对话方式让 Agent 读写文件、执行命令、搜索网页
- 自托管一个带 Web UI 与 OpenAI 兼容 API 的 Agent 网关
- 为多个 LLM 提供商配置降级链以应对限流
- 让 Agent 通过 MCP 服务器扩展更多工具

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: PasClaw is an ultra-lightweight personal AI agent written in Delphi Object Pascal. It is a Delphi/FPC port inspired 
> L65: **LLM providers** — ~26-entry catalog covering Anthropic Messages, OpenAI Chat Completions, Google Gemini `generate

## 星数曲线

```mermaid
xychart-beta
    title "FMXExpress/PasClaw 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-30", "2027-01-02"]
    y-axis "stars" 69 --> 79
    line [70, 71, 72, 73, 74, 78, 78]
```

2026-12-04 70 → 2027-01-02 78（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `79567cddb1ab` · [字段定义](../../DATASET.md)*
