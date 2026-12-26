# YawLabs/tailscale-mcp

⭐ 42 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/YawLabs/tailscale-mcp) · [官网](https://yaw.sh/mcp-servers/tailscale-mcp/) · 组织维护

**面向 AI 助手的 Tailscale 网络管理 MCP 服务器**

将 Tailscale v2 管理 API 封装为 MCP 工具供 AI 客户端调用：98 个管理 API 工具 + 12 个可选本地 CLI 诊断工具 + 1 个常驻目录工具，覆盖设备、ACL、DNS、密钥、用户、邀请、webhooks、日志流等。写操作通过 readOnlyHint/destructiveHint/idempotentHint 注解声明性质，供客户端对变更操作做门控。提供 TAILSCALE_PROFILE/TOOLS/READONLY 等环境变量裁剪工具面，声称有 2300+ 单元测试。需要 Tailscale Admin API key 运行。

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

- 98 个管理 API 工具覆盖 Tailscale v2 API（设备/ACL/DNS/密钥/用户等）
- 每个工具带 Zod 校验输入模式与 readOnlyHint/destructiveHint 注解
- TAILSCALE_PROFILE/TAILSCALE_TOOLS/TAILSCALE_READONLY 三种工具裁剪机制
- 常驻 tailscale_tool_groups 工具向 agent 说明被裁剪工具的情况

## 适用场景

- 让 Claude Code/Cursor 等 agent 查询和梳理 tailnet 设备状态
- 通过自然语言起草 ACL 变更并生成 diff
- 审计日志查询：定位 DNS 或 ACL 的历史变更
- 批量轮换过期 auth key 并按原标签重建

## 场景标签

 · 领域:网络/基础设施运维

## 证据(README 行号)

> L12: **Ask your agent questions about your tailnet and have it act on the answers.** 98 admin-API tools + 12 optional lo
> L36: - **Cross-client, and updates arrive as a version bump.** An MCP server works in Claude Code, Claude Desktop, Curso

## 星数曲线

```mermaid
xychart-beta
    title "YawLabs/tailscale-mcp 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-26"]
    y-axis "stars" 38 --> 43
    line [39, 40, 41, 42, 42]
```

2026-11-27 39 → 2026-12-26 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ecc23003a3c0` · [字段定义](../../DATASET.md)*
