# YawLabs/caddy-mcp

⭐ 16 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/YawLabs/caddy-mcp) · [官网](https://yaw.sh/mcp-servers/caddy-mcp/) · 组织维护

**供 AI 客户端调用、完整覆盖 Caddy admin API 的 MCP 服务器**

将 Caddy admin API 封装为 MCP 服务器，提供 18 个工具、4 个资源与 2 个资源模板、3 个工作流 prompt，覆盖配置、路由、反向代理、TLS、PKI、metrics 等全部 admin API 端点。写入采用 ETag（If-Match）避免并发覆盖，默认幂等 PATCH、根配置写入需 confirm 并先快照，工具声明 readOnlyHint 等注解。以 npm 包分发，支持 Claude Code、Cursor 等客户端接入，运行于 Node 或 oam 运行时。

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

- 覆盖 Caddy admin API 全部端点的 18 个工具与 4 个资源
- ETag（If-Match）安全并发写入，412 错误以可读消息呈现
- 根配置写入需 confirm=true 且先做快照，支持持久化快照目录
- 支持 unix socket 管理端点与可选 oam 沙箱

## 适用场景

- 通过 Claude Code 等对话客户端管理 Caddy 反向代理配置
- 查询已配置路由与 Prometheus metrics
- 以 ETag 保护的多端协作场景修改 Caddy 配置

## 场景标签

 · 领域:Web 服务器运维/MCP 工具

## 证据(README 行号)

> L11: **Manage Caddy web servers from Claude Code, Cursor, and any MCP client.** 18 tools, 4 resources + 2 resource templ

## 星数曲线

```mermaid
xychart-beta
    title "YawLabs/caddy-mcp 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-26", "2026-12-31"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-02 15 → 2026-12-31 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8a71860b9f7c` · [字段定义](../../DATASET.md)*
