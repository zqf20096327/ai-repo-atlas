# osaurus-ai/osaurus

⭐ 8,244 · Swift · MIT · 推送 2026-12-03 · [GitHub](https://github.com/osaurus-ai/osaurus) · [官网](https://osaurus.ai) · 组织维护

**macOS 本地 AI 代理运行时：管理模型、记忆、工具与代理**

纯 Swift 编写的开源 macOS 代理框架：单一 Orchestrator 助手调度多个自定义代理，每个代理有独立提示、模型、工具、记忆与工作目录。支持本地 MLX 模型、Apple Foundation Models 与多家云端模型；代理、记忆与密钥本地存储，可完全离线运行。同时作为本地服务器提供 OpenAI/Anthropic/Ollama/Open Responses 格式的兼容端点，并双向支持 MCP。需 macOS 15.5+ 与 Apple Silicon，沙箱 VM 需 macOS 26+。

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

- 本地服务器提供 OpenAI/Responses/Anthropic/Ollama 四种 drop-in API 端点
- 代理循环、工作流、定时自动化、分层记忆与文档知识库
- 双向 MCP：既是 MCP server 又是可接远程 MCP 的客户端
- 云发送前的本地隐私过滤器，替换姓名/邮箱/密钥等敏感信息

## 适用场景

- 在 Mac 上离线运行带记忆与工具的本地 AI 代理
- 给已有 OpenAI/Anthropic/Ollama 客户端提供本地推理端点
- 用工作流与自动化定时执行多步骤任务
- 让代理操作日历、邮件等 Apple 原生应用

## 场景标签

`工作流自动化` `推理引擎` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L39: Osaurus keeps it on your Mac. Your agents, memory, tools, and keys live locally, work fully offline with local mode
> L69: - **MCP, both ways**: Osaurus is an MCP server for other clients, and an MCP client that connects to remote MCP ser
> L113: |OpenAI|`http://127.0.0.1:1337/v1/chat/completions`|

## 星数曲线

```mermaid
xychart-beta
    title "osaurus-ai/osaurus 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 8060 --> 8260
    line [8095, 8099, 8076, 8147, 8157, 8160, 8161, 8162, 8166, 8168, 8173, 8180, 8184, 8188, 8189, 8192, 8205, 8203, 8210, 8213, 8216, 8218, 8223, 8233, 8243, 8244]
```

2026-11-01 8,095 → 2026-12-04 8,244（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c9f24c4031d0` · [字段定义](../../DATASET.md)*
