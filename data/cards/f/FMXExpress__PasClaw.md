# FMXExpress/PasClaw

⭐ 74 · Pascal · MIT · 推送 2026-12-23 · [GitHub](https://github.com/FMXExpress/PasClaw) · [官网](https://pasclaw.dev/) · 个人维护

**Object Pascal 编写的轻量个人 AI agent 框架，带 CLI 助手与网关**

用 Delphi Object Pascal 编写、可被 Free Pascal 编译的个人 AI agent：核心是命令行助手，通过工具调用完成文件读写、代码补丁、shell 执行、网页搜索与抓取、记忆检索等任务。机制上提供约 26 个 LLM 提供商目录、主备模型 fallback 链、可选自动路由、MCP 集成、HTTP 网关与 OpenAI 兼容 API、嵌入式 Web UI、定时任务与技能系统；子代理可并行扇出。原生构建需本机 make 编译（约 4–5 MB 单文件二进制，运行时依赖 SQLite 库与 OpenSSL），另提供 Docker 镜像及 DOS/Windows XP 构建。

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

- 约 26 项 LLM 提供商目录，覆盖 Anthropic/OpenAI/Gemini 三种协议族并支持 SSE 流式
- fallback 链与按模型 fallback、可配置的确定性自动路由
- 内置约 20 类工具：沙盒文件操作、补丁、shell、多引擎搜索、FTS5+本地向量混合记忆检索
- HTTP 网关 + OpenAI 兼容 API + 嵌入式 Web UI/桌面客户端，支持 MCP 与子代理

## 适用场景

- 在本机终端运行一个可调用工具的个人 AI 助手
- 通过 OpenAI 兼容网关把 agent 能力接入自有应用
- 在 DOS/Windows XP 等旧平台通过桥接调用现代模型
- 编排多代理团队与定时任务自动化工作流

## 场景标签

`Agent 框架` `AI 助手` `多智能体` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1202299ad496` · [字段定义](../../DATASET.md)*
