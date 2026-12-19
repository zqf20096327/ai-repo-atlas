# YawLabs/tailscale-mcp

⭐ 42 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/YawLabs/tailscale-mcp) · [官网](https://yaw.sh/mcp-servers/tailscale-mcp/) · 组织维护

**让 AI 助手通过 MCP 管理 Tailscale 网络的服务器**

一个 MCP 服务器，将 Tailscale v2 管理 API 封装为 98 个带 Zod 输入校验的工具（覆盖设备、ACL、DNS、密钥、用户、邀请、webhook、日志流等）+ 12 个可选本地 CLI 诊断工具 + 1 个常驻目录工具。支持通过环境变量按 profile/分组/只读三种方式裁剪工具面，写操作工具带 readOnlyHint/destructiveHint/idempotentHint 标注供客户端拦截。需配置 TAILSCALE_API_KEY，以 npm 包分发，README 另提及 2300+ 单元测试。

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

- 98 个管理 API 工具 + 12 个本地 CLI 诊断工具覆盖 Tailscale v2 API
- 三档工具裁剪：TAILSCALE_PROFILE 预设 / TAILSCALE_TOOLS 分组 / TAILSCALE_READONLY 只读
- 写操作工具带 readOnlyHint/destructiveHint/idempotentHint 标注
- 常驻 tailscale_tool_groups 工具向 agent 说明被裁剪的工具

## 适用场景

- 让 agent 排查长期未上线且禁用过期的设备
- 让 agent 汇总审计日志中的 DNS 变更记录
- 让 agent 起草并校验 ACL 变更 diff
- 批量轮换 90 天以上的旧 auth key

## 场景标签

 · 领域:网络/基础设施管理

## 证据(README 行号)

> L12: **Ask your agent questions about your tailnet and have it act on the answers.** 98 admin-API tools + 12 optional lo
> L36: - **Cross-client, and updates arrive as a version bump.** An MCP server works in Claude Code, Claude Desktop, Curso

## 星数曲线

```mermaid
xychart-beta
    title "YawLabs/tailscale-mcp 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 35 --> 43
    line [36, 37, 38, 39, 40, 41, 42, 42]
```

2026-11-20 36 → 2026-12-19 42（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `37f110c38900` · [字段定义](../../DATASET.md)*
