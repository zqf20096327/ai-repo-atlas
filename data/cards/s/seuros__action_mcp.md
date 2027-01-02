# seuros/action_mcp

⭐ 128 · Ruby · MIT · 推送 2026-12-29 · [GitHub](https://github.com/seuros/action_mcp) · 个人维护

**给 Rails 应用添加 MCP 服务器能力的 Ruby Engine**

ActionMCP 是一个 Rails Engine，为 Rails 应用提供 MCP 服务器功能：提供 Tools、Prompts、Resource Templates 的基类，带认证的 Gateway，以及实现 JSON-RPC 的 Rack endpoint。单个端点同时支持无状态（2026-07-28）与有状态（2025-11-25）两种协议版本；支持工具参数 JSON Schema 校验、用户同意（consent）、表单式 input 请求、结构化输出、长任务（Tasks）、分页、自定义 vendor JSON-RPC 方法和 MCP Apps UI 视图。面向网络部署，STDIO transport 不在范围内。要求 Ruby 4.0+、Rails 8.1.1+，数据库支持 PostgreSQL 或 SQLite3。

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

- 单一端点按请求选择无状态/有状态两种 MCP 协议版本
- 工具参数支持 JSON Schema 关键字校验，可用 proc 按客户端动态生成枚举
- 提供 consent 授权、表单式 request_input!、structured output 与有状态长任务（Tasks）
- 可注册自定义 vendor JSON-RPC 方法，支持配置分页与会话存储类型

## 适用场景

- 把现有 Rails 应用的业务能力通过 MCP 暴露给 LLM 客户端
- 为 Rails 项目搭建需要认证的 MCP 工具/资源服务端
- 需要同时服务无状态与有状态 MCP 客户端的部署场景

## 场景标签

 · 领域:LLM 基础设施/MCP 服务端框架

## 证据(README 行号)

> L3: **ActionMCP** adds Model Context Protocol (MCP) server capability to Ruby on Rails applications.
> L7: ActionMCP gives you base classes for **Tools**, **Prompts** and **Resource Templates**, a Gateway for authentication

## 星数曲线

```mermaid
xychart-beta
    title "seuros/action_mcp 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 124 --> 130
    line [125, 128, 129, 128, 128]
```

2026-12-04 125 → 2027-01-02 128（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `92da5f4cfcdd` · [字段定义](../../DATASET.md)*
