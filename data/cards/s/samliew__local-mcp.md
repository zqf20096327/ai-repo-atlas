# samliew/local-mcp

⭐ 6 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/samliew/local-mcp) · [官网](https://samliew.github.io/local-mcp/) · 个人维护

**经认证的本地 MCP 网关：把本地能力安全暴露给 AI 客户端**

单进程 MCP 网关，将浏览器、文件、终端、桌面、下载、外部 API/MCP 连接器、本地数据库与定时 DAG 自动化等服务暴露给本地与云端 AI 客户端（Claude Web、ChatGPT、Antigravity、Cursor）。通过 Tailscale Funnel、Cloudflare Tunnel 发布或仅限回环访问；提供 OAuth 2.1/令牌双认证、SSRF 防护、只读模式、ApprovalQueue 审批、审计日志与仅限本机的仪表盘。各服务附带由 LLM 驱动的 Task Agent，支持本地与云端模型供应商配置。MIT 许可，经 npm 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 MCP 网关（127.0.0.1:8932）经 Tailscale Funnel 或 Cloudflare Tunnel 发布
- OAuth 2.1 + PKCE 与作用域令牌双认证，SSRF/域名防护与 ApprovalQueue 审批
- 浏览器/文件夹/终端/桌面/下载/连接器/数据库/自动化八大服务模块
- 仅限回环的本地仪表盘，含审批队列、kill-switch 与审计日志

## 适用场景

- 让 Claude Web、ChatGPT、Cursor 等 AI 客户端安全操作本机浏览器与文件
- 通过审批队列管控 AI 对终端命令和数据库写入的执行
- 用 cron 定时 DAG 编排跨服务的自动化工作流
- 在远端通过 Tailscale 访问家里机器的桌面与下载管理

## 场景标签

`工作流自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: Expose private local capabilities — **browser**, **files**, **terminal**, **desktop**, **downloads**, **authenticat
> L124: Task-agent tools (🤖 above) use an LLM to plan and act. Each service owns its own **Task Agent** settings (enable, 

## 星数曲线

```mermaid
xychart-beta
    title "samliew/local-mcp 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-25 6 → 2026-12-26 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `457a9e2707e7` · [字段定义](../../DATASET.md)*
