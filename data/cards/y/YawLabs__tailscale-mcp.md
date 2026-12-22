# YawLabs/tailscale-mcp

⭐ 42 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/YawLabs/tailscale-mcp) · [官网](https://yaw.sh/mcp-servers/tailscale-mcp/) · 组织维护

**让 AI 助手通过 MCP 管理你的 Tailscale tailnet**

一个 MCP 服务器，将 Tailscale v2 管理 API 封装为 98 个类型化工具（覆盖设备、ACL、DNS、密钥、用户、webhooks、日志流等），外加 12 个可选本地 CLI 诊断工具和 1 个常驻目录工具。作用是让 agent 在一轮对话中组合多端点工作流（如审计日志分析、ACL 草拟、密钥轮换）。通过 Zod schema 验证输入，写操作声明 readOnlyHint/destructiveHint/idempotentHint 注解供客户端控制；支持按预设或分组裁剪暴露的工具子集，README 称含 2300+ 单元测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 98 个 admin-API 工具 + 12 个可选本地 CLI 诊断工具，覆盖 Tailscale v2 API
- 每个工具用 Zod schema 验证输入并返回结构化响应
- 写操作声明 readOnlyHint/destructiveHint/idempotentHint 注解
- TAILSCALE_PROFILE/TOOLS/READONLY 三种环境变量裁剪暴露的工具集

## 适用场景

- 让 AI 助手查询哪些设备 30 天未上线且关闭了密钥过期
- 通过 agent 汇总审计日志中的 DNS 变更记录
- 让 agent 草拟并校验 ACL 变更 diff 后再手动应用
- 批量轮换超过 90 天的旧 auth key

## 场景标签

 · 领域:网络基础设施管理/AI agent 工具

## 证据(README 行号)

> L12: **Ask your agent questions about your tailnet and have it act on the answers.** 98 admin-API tools + 12 optional lo
> L36: - **Cross-client, and updates arrive as a version bump.** An MCP server works in Claude Code, Claude Desktop, Curso

## 星数曲线

```mermaid
xychart-beta
    title "YawLabs/tailscale-mcp 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-22"]
    y-axis "stars" 37 --> 43
    line [38, 39, 40, 41, 42, 42]
```

2026-11-23 38 → 2026-12-22 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f0c58b6335db` · [字段定义](../../DATASET.md)*
