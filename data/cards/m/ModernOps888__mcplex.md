# ModernOps888/mcplex

⭐ 14 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ModernOps888/mcplex) · [官网](https://infinitytechstack.uk/mcplex) · 组织维护

**面向 AI agent 开发者的 MCP 智能网关：路由工具、控制访问、节省上下文**

用 Rust 编写的单二进制 MCP 网关，位于 AI agent 与多个 MCP 服务器之间：按 keyword/n-gram 路由工具调用，仅返回 3 个 meta-tool（约 200 tokens）以减少注入上下文的工具定义；提供 API-key 认证、RBAC、速率限制、响应缓存与审计日志，支持 stdio 与 Streamable HTTP 两种传输。通过安装脚本、cargo 或源码构建部署，可注册为 systemd/launchd 服务运行，内置仪表盘。README 注明其不检测上游工具的 prompt injection 或 tool poisoning。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- meta-tool 模式：tools/list 仅返回 3 个元工具，按需通过 mcplex_find_tools 发现工具
- 支持 stdio（持久子进程）与 Streamable HTTP（连接池）两种 MCP 传输
- API-key 认证、RBAC、速率限制、响应缓存与审计日志（含敏感键脱敏）
- 兼容任意支持 Streamable HTTP 的 MCP 客户端，附带 stdio↔HTTP bridge

## 适用场景

- 我的 agent 接了 20 多个 MCP 服务器，上下文被工具定义塞满，需要按需路由
- 团队需要给不同成员的 agent 分配不同的 MCP 工具访问权限并留审计记录
- 想在不重启生产服务的情况下统一管理多个 MCP 服务器
- 跟踪 agent 工具调用的成本、延迟与路由情况

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L27: MCPlex is a **single-binary Rust gateway** that sits between your AI agent and MCP servers:
> L100: Point your MCP client to `http://127.0.0.1:3100/mcp` and open the dashboard at `http://127.0.0.1:9090`.
> L157: MCPlex is a **transparent MCP proxy**: any MCP client that supports Streamable HTTP can connect to it. Your agent 
> L224: MCPlex is model-agnostic and routes any MCP-compliant client traffic regardless of which LLM is driving it. These 

## 星数曲线

```mermaid
xychart-beta
    title "ModernOps888/mcplex 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [15, 14, 14]
```

2026-11-30 15 → 2026-12-29 14（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `16e6da5a1303` · [字段定义](../../DATASET.md)*
