# YawLabs/tailscale-mcp

⭐ 42 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/YawLabs/tailscale-mcp) · [官网](https://yaw.sh/mcp-servers/tailscale-mcp/) · 组织维护

**把 Tailscale 网络管理暴露给 AI 助手的 MCP 服务器**

npm 发布的 MCP 服务器（@yawlabs/tailscale-mcp），封装 Tailscale v2 管理 API：97 个 admin-API 工具、6 个可选本地 CLI 诊断、1 个常驻目录工具，覆盖设备、ACL、DNS、密钥、用户、webhooks、日志流等。面向在 MCP 客户端中操作 tailnet 的使用者，让 agent 组合多端点工作流。每个工具带 Zod 校验 schema 与 readOnlyHint/destructiveHint 提示供客户端把关写操作；提供 TAILSCALE_PROFILE/TOOLS/READONLY 等环境变量裁剪工具面；带 1900+ 单元测试与可选 live-tailnet 集成测试。运行需 Tailscale API key。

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

- 97 个 admin-API 工具覆盖 Tailscale v2 API 的设备/ACL/DNS/密钥/用户等资源
- 每个工具声明 readOnlyHint/destructiveHint/idempotentHint，支持客户端按配置把关写操作
- TAILSCALE_PROFILE/TOOLS/READONLY 三种可组合的过滤器裁剪暴露的工具集
- 1900+ 单元测试与可选的 live-tailnet 集成测试套件

## 适用场景

- 让 agent 查询 30 天未上线且关闭密钥过期的设备
- 让 agent 汇总审计日志中的 DNS 变更
- 让 agent 起草并校验 ACL 变更 diff 后由人应用
- 在工具过多时按组裁剪 MCP 服务器暴露的工具面

## 场景标签

 · 领域:网络管理/基础设施运维

## 证据(README 行号)

> L12: **Ask your agent questions about your tailnet and have it act on the answers.** 97 admin-API tools + 6 optional loc
> L36: - **Cross-client, and updates arrive as a version bump.** An MCP server works in Claude Code, Claude Desktop, Curso

## 星数曲线

```mermaid
xychart-beta
    title "YawLabs/tailscale-mcp 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 35 --> 43
    line [36, 37, 38, 39, 40, 41, 42, 42]
```

2026-11-18 36 → 2026-12-17 42（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c1585ace94eb` · [字段定义](../../DATASET.md)*
