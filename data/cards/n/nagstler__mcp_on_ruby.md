# nagstler/mcp_on_ruby

⭐ 96 · Ruby · MIT · 推送 2026-11-28 · [GitHub](https://github.com/nagstler/mcp_on_ruby) · 个人维护

**把 Rails 控制器暴露为 MCP 工具的 Gem**

一个 Ruby Gem，将现有 Rails 控制器转换为 Model Context Protocol 工具，供 Claude、Cursor 等 MCP 客户端调用。核心机制是工具调用走原有路由、中间件、认证与授权栈：HTTP 传输转发 Authorization 头，stdio 传输配置 stdio 用户身份；写操作需显式声明 write: true，并提供只读开关、来源校验与通知事件。基于官方 mcp gem 构建，支持 Rails 7.1–8.1 与 Ruby 3.2+。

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

- 控制器即工具：复用路由、认证、策略与序列化，无需平行 API
- HTTP（Streamable HTTP）与 stdio 双传输，支持 Claude Code/Desktop、Cursor、MCP Inspector
- 安全默认：写操作需 write: true，提供 allow_writes 开关与浏览器来源防护
- RSpec 集成（mcp_call/mcp_tools）与 ActiveSupport::Notifications 事件

## 适用场景

- 让已有 Rails 应用的接口可被 AI agent 以用户身份调用
- 在复用现有认证与授权的前提下向 MCP 客户端暴露工具
- 通过 bin/rails mcp:tools 与 mcp:doctor 检查工具暴露与配置

## 场景标签

 · 领域:AI 生态/MCP 服务端框架

## 证据(README 行号)

> L3: **Make your Rails app usable by AI agents.**
> L5: Your existing controllers become Model Context Protocol tools, running through
> L41: - **Built on the official SDK.** The protocol layer is the official `mcp` gem, so protocol updates arrive without a

## 星数曲线

```mermaid
xychart-beta
    title "nagstler/mcp_on_ruby 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-12-01"]
    y-axis "stars" 94 --> 98
    line [97, 95, 97, 95, 96, 96]
```

2026-10-29 97 → 2026-12-01 96（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `7e087a3f3dde` · [字段定义](../../DATASET.md)*
