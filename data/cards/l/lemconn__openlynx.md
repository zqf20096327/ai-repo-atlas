# lemconn/openlynx

⭐ 200 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/lemconn/openlynx) · 组织维护

**自托管 LLM 与 MCP 网关：单一二进制接入多协议模型服务**

以单个二进制发布的自托管 LLM 与 MCP 网关：接受 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Gemini generateContent 等多种客户端协议，并在上游协议不同时做转换；内置 Anthropic、DeepSeek、Google、OpenAI 四个 provider，也支持自定义上游。管理 API、Web 控制台共用 127.0.0.1:19530 端口，配置与请求日志存于本地 SQLite。支持控制台/YAML/命令行三种运行方式、后台模式与自升级命令。面向需要统一接入多家模型服务的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议接入与协议转换（OpenAI/Anthropic/Gemini 协议）
- 内置 Anthropic、DeepSeek、Google、OpenAI provider，可添加自定义上游
- MCP 网关：每个 MCP 服务暴露于 /mcp/{id} 并带工具 allowlist
- 控制台/YAML/单模型命令行三种运行方式，支持后台模式与自升级

## 适用场景

- 本地统一代理 Claude Code、Codex、Gemini CLI 等客户端到多家模型服务
- 为不同协议的客户端与上游之间做协议转换
- 通过网关统一暴露 MCP 服务并管理工具白名单

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8:  A self-hosted LLM and MCP gateway in a single binary.
> L18: - **Multi-protocol clients.** Accepts OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, Gemini generat

## 星数曲线

```mermaid
xychart-beta
    title "lemconn/openlynx 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-18"]
    y-axis "stars" 199 --> 201
    line [200, 200]
```

2026-12-09 200 → 2026-12-18 200（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `74ff3a668d29` · [字段定义](../../DATASET.md)*
