# enthouan/simplelogin-mcp

⭐ 20 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/enthouan/simplelogin-mcp) · [官网](https://simplelogin-mcp.com) · 个人维护

**面向 SimpleLogin 用户的自托管 MCP 服务器，管理邮件别名**

为已有 SimpleLogin 账户的用户提供的独立 Model Context Protocol 服务器，非 SimpleLogin/Proton 官方产品。兼容 MCP 客户端通过它创建与管理别名、查看别名活动元数据、管理 reverse alias、邮箱、自定义域名设置与账户信息；服务器不读取邮件正文，也不代发邮件。支持本地 stdio 与 Streamable HTTP 两种传输，提供 GHCR/Docker Hub 镜像，默认仅绑定 loopback，非回环启动要求 MCP_AUTH_TOKEN，永久删除操作需显式确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供别名、联系人/反向别名、邮箱、自定义域名、通知与账户设置的工具目录
- 支持 stdio 与 Streamable HTTP 传输，默认绑定 loopback
- 提供 GHCR 与 Docker Hub 发布镜像（linux/amd64 与 linux/arm64）
- 可通过 SIMPLELOGIN_ENABLED_TOOLS/DISABLED_TOOLS 限制暴露的工具

## 适用场景

- 在 MCP 客户端中直接创建、整理与启停 SimpleLogin 邮件别名
- 审计别名的转发/回复/拦截/退回活动元数据
- 自托管 SimpleLogin 实例的用户通过 MCP 接入其 API

## 场景标签

 · 领域:邮件/隐私工具/MCP基础设施

## 证据(README 行号)

> L3: An independent, self-hostable Model Context Protocol server for
> L4: existing SimpleLogin users. It lets compatible MCP clients create and
> L198: |`TRANSPORT`|Literal `stdio` or `http`; defaults to `http`.|

## 星数曲线

```mermaid
xychart-beta
    title "enthouan/simplelogin-mcp 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20"]
    y-axis "stars" 16 --> 21
    line [18, 17, 18, 19, 20, 20]
```

2026-11-21 18 → 2026-12-20 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `45cdd73e9388` · [字段定义](../../DATASET.md)*
