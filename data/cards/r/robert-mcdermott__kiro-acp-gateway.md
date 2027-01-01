# robert-mcdermott/kiro-acp-gateway

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/robert-mcdermott/kiro-acp-gateway) · 个人维护

**让脚本与编程工具经 OpenAI/Anthropic 协议调用 Kiro CLI 的 API 网关**

围绕 Kiro CLI 的 ACP 协议构建的三层工具：Python 异步 ACP 客户端库（JSON-RPC 传输、会话、权限策略、文件系统与终端处理器）、一次性提示与交互式聊天的 CLI，以及把 Kiro 暴露为 OpenAI Chat Completions/Responses/Completions 与 Anthropic Messages API 的 HTTP 网关，使 Claude Code、Codex、OpenCode 与官方 SDK 能驱动 Kiro。支持 v2/v3 双引擎、细粒度权限规则、API key 鉴权、工作目录白名单与会话恢复。要求 macOS/Linux、Python 3.11+、uv 与已登录的 Kiro CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 暴露 OpenAI Chat Completions/Responses/Completions 与 Anthropic Messages 四种 API
- Python 异步 ACP 客户端库：JSON-RPC、类型化事件流、权限策略
- kind=/tool=/title= 规则选择器与 Claude Code 权限语法兼容的权限控制
- v2/v3 双引擎与会话列表、恢复与删除

## 适用场景

- 让 Claude Code、Codex 等编程工具接入 Kiro CLI 作为后端
- 在 shell 脚本与自动化流程中调用 Kiro 完成提示任务
- 为本机多个项目统一提供带鉴权与权限控制的 Kiro 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: |`kiro_acp.acp`|A complete async ACP client library for Python: JSON-RPC transport, sessions, prompt turns as typed
> L15: |`kiro-gateway`|An HTTP gateway that exposes Kiro through the **OpenAI Chat Completions**, **OpenAI Responses**, le

## 星数曲线

```mermaid
xychart-beta
    title "robert-mcdermott/kiro-acp-gateway 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-12-20", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 12
    line [5, 10, 11, 11]
```

2026-10-18 5 → 2027-01-01 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `36d01026d205` · [字段定义](../../DATASET.md)*
