# ente0/mcpstrike

⭐ 14 · Python · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/ente0/mcpstrike) · 个人维护

**MCP 服务器+Ollama 驱动的自主渗透测试框架**

由三部分组成：MCP 服务器（FastMCP，暴露 14-15 个会话/命令管理工具）、终端 TUI 客户端（驱动 Ollama LLM 调用 MCP 工具）与可选的轻量本地后端。通过 Model Context Protocol 连接 nmap、sqlmap、dalfox 等安全工具，支持自主或引导式渗透测试、会话持久化、渗透测试提示词模板生成（含 test-type 与 out-of-scope 文件格式）。依赖外部 hexstrike_server（8888 端口）或自带后端；本地 MCP 通信强制 bearer token 与固定 TLS 身份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FastMCP 服务器暴露 14 个会话/命令管理 MCP 工具
- TUI 客户端驱动 Ollama LLM，支持自主 agent 模式与运行时切换模型
- 内置渗透测试提示词模板生成器（full/web_app/network/black_box/gray_box 测试类型）
- 本地 MCP 端点强制 bearer token 与 pinned TLS；后端通道使用 AES-GCM + HMAC

## 适用场景

- 在终端中让 LLM 自主或引导式执行渗透测试流程
- 通过 MCP 协议把本地安全工具接入 LLM 调用链
- 用模板生成器快速产出不同测试类型的渗透测试提示词

## 场景标签

`网络安全` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10: ### MCP server + Ollama-driven autonomous penetration testing framework.
> L28: |`mcpstrike-server`|MCP server exposing 15 tools for session/command management|8889|

## 星数曲线

```mermaid
xychart-beta
    title "ente0/mcpstrike 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `867d0e5d8f3d` · [字段定义](../../DATASET.md)*
