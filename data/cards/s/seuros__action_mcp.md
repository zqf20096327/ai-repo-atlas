# seuros/action_mcp

⭐ 128 · Ruby · MIT · 推送 2026-12-18 · [GitHub](https://github.com/seuros/action_mcp) · 组织维护

**为 Rails 应用添加 MCP 协议服务器能力的 Engine**

ActionMCP 是一个 Ruby on Rails Engine，为应用添加 Model Context Protocol 服务器能力：提供 Tools、Prompts、Resource Templates 基类，带认证的 Gateway，以及 JSON-RPC Rack 端点。单一端点按请求选择无状态（2026-07-28）或有状态（2025-11-25）两种协议版本；支持参数 JSON Schema 校验、用户同意机制（requires_consent!）、表单式输入请求（request_input!）、结构化输出、长任务（MCP Tasks）、分页、自定义 vendor 方法与会话存储配置。面向需要让 LLM 通过 MCP 访问应用数据与操作的 Rails 开发者；仅支持网络部署，STDIO 传输不在范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Tools/Prompts/Resource Templates 基类与认证 Gateway
- 单一端点同时服务无状态与有状态两种协议版本
- 支持 consent、elicitation 输入请求、结构化输出与 MCP Tasks
- 支持自定义 vendor JSON-RPC 方法与配置化会话存储

## 适用场景

- 让 LLM 通过 MCP 调用 Rails 应用中的业务工具
- 为已有 Rails 应用暴露 prompts 与动态资源模板
- 运行需要用户授权或长时间执行的 MCP 工具任务

## 场景标签

 · 领域:LLM 基础设施/MCP 协议

## 证据(README 行号)

> L3: **ActionMCP** adds Model Context Protocol (MCP) server capability to Ruby on Rails applications.
> L7: ActionMCP gives you base classes for **Tools**, **Prompts** and **Resource Templates**, a Gateway for authentication

## 星数曲线

```mermaid
xychart-beta
    title "seuros/action_mcp 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 124 --> 126
    line [125, 125]
```

2026-11-19 125 → 2026-12-18 125（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `adea98577c77` · [字段定义](../../DATASET.md)*
