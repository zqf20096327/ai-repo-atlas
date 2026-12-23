# YawLabs/tailscale-mcp

⭐ 42 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/YawLabs/tailscale-mcp) · [官网](https://yaw.sh/mcp-servers/tailscale-mcp/) · 组织维护

**让 AI 助手通过 MCP 管理 Tailscale 网络的 MCP server**

面向 AI 助手的 Tailscale MCP 服务器，把 Tailscale v2 管理 API 封装为 98 个工具（设备、ACL、DNS、密钥、用户、邀请、webhook、日志流等），另含 12 个可选本地 CLI 诊断工具与 1 个常驻目录工具。每个工具带 Zod 输入校验和 readOnlyHint/destructiveHint 等标注供客户端拦截写操作；可通过环境变量按预设、分组或只读模式裁剪暴露的工具面。以 npm 包分发，通过 .mcp.json 接入 MCP 客户端，需 Tailscale API key。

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

- 98 个管理 API 工具覆盖设备、ACL、DNS、密钥、用户、webhook、日志流等
- 工具级 readOnlyHint/destructiveHint/idempotentHint 标注供客户端拦截写操作
- TAILSCALE_PROFILE/TAILSCALE_TOOLS/TAILSCALE_READONLY 三种方式裁剪工具面
- 声明 2300+ 单元测试与可选 live-tailnet 集成测试

## 适用场景

- 在 Claude Code 或 Cursor 里用自然语言查询和管理 tailnet 设备
- 让 agent 汇总审计日志并起草 ACL 变更 diff
- 以只读模式接入，限制 agent 仅做查询
- 批量轮换过期 auth key 或为 CI 创建 OAuth 客户端

## 场景标签

 · 领域:网络管理/LLM 基础设施

## 证据(README 行号)

> L12: **Ask your agent questions about your tailnet and have it act on the answers.** 98 admin-API tools + 12 optional lo
> L36: - **Cross-client, and updates arrive as a version bump.** An MCP server works in Claude Code, Claude Desktop, Curso
> L84: {

## 星数曲线

```mermaid
xychart-beta
    title "YawLabs/tailscale-mcp 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-23"]
    y-axis "stars" 37 --> 43
    line [38, 39, 40, 41, 42, 42]
```

2026-11-24 38 → 2026-12-23 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `dcc546c7faf3` · [字段定义](../../DATASET.md)*
