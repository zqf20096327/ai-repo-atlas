# webxtekstudio/hestiacp-mcp

⭐ 4 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/webxtekstudio/hestiacp-mcp) · [官网](https://www.npmjs.com/package/@webxtekstudio/hestiacp-mcp) · 组织维护

**面向管理员的 HestiaCP/Linux 主机 MCP 服务器**

TypeScript 编写的 Model Context Protocol 服务器（v1.3.2），通过 stdio 或可选 Streamable HTTP 让 MCP 客户端以 SSH 或 HestiaCP REST API 管理主机。默认 basic 模式只读、fail-closed，含 Zod 校验、密钥脱敏、高风险操作需人工确认；按 HESTIACP_MODE 分 4 级权限（47-229 个工具），支持最多 64 台服务器的多机管理与 RBAC 范围限定，并提供主机探测、加固建议、诊断取证等只读工具。分发于 npm 与 GHCR，要求 Node.js >= 22。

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

- basic/medium/pro/ultra 四级访问模式，默认只读 fail-closed
- 单连接管理最多 64 个 SSH/REST 目标并支持 RBAC 范围限定
- 系统/破坏性工具需 MCP 表单确认或一次性 HMAC 令牌
- 提供 526 命令目录、主机情报探测与 22 个静态 MCP Resources

## 适用场景

- 让 Claude Desktop / Cursor 等 MCP 客户端安全执行服务器运维任务
- 多台 HestiaCP 主机的集中健康审计与加固巡检
- 对站点故障做日志与队列的诊断排查

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: Clean-room TypeScript MCP (Model Context Protocol) server (`v1.3.2`) for **HestiaCP** (`1.10.10`) and **Linux host 
> L79: Any client implementing the Model Context Protocol over `stdio` or stateless Streamable HTTP (`--http`) works out o

## 星数曲线

```mermaid
xychart-beta
    title "webxtekstudio/hestiacp-mcp 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c8da4fac4b6b` · [字段定义](../../DATASET.md)*
