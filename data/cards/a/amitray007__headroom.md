# amitray007/headroom

⭐ 91 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/amitray007/headroom) · [官网](https://headroom.theblank.club) · 个人维护

**自托管仪表盘：集中查看各 AI 订阅账号的额度、重置与支出**

自托管的 Web 仪表盘，聚合用户付费的多个 AI 订阅账号：通过一次登录后后台定时刷新，读取各服务商的私有端点或官方 API，展示会话/周限额、信用余额、重置时间线与折算支出，并提供账号比较、用量分析、Telegram/webhook 告警与钱包统计。凭据以 AES-256-GCM 加密存于自有服务器，明确不提供云版本；默认只读，监控不发送模型请求。提供安装脚本、Homebrew、包运行器、Docker 与源码运行方式，并内置只读 MCP server 供 Claude Code 等客户端查询额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Claude、Codex、Cursor、Copilot、Grok、Antigravity、Vercel AI Gateway 七个服务商
- 每服务商多账号管理，Compare 功能按剩余额度排序并推荐下一个可用账号
- 读取私有端点并声明账号可能被服务商限制/封禁的风险
- 内置只读 MCP server，供 agent 客户端查询账户额度

## 适用场景

- 同时持有多个 AI 订阅账号，想在一张页面看所有剩余额度与重置时间
- 在限额耗尽前通过 Telegram/webhook 收到提醒
- 按币种汇总各服务商的订阅与用量支出
- 让 Claude Code/Codex 等 agent 通过 MCP 查询当前可用额度

## 场景标签

 · 领域:AI 工具/账号与用量管理

## 证据(README 行号)

> L7: Self-hosted dashboard for Claude, Codex, Cursor, Copilot, Grok, Antigravity and Vercel AI Gateway.
> L31: Headroom signs in to each account once, refreshes them in the background, and shows everything on one page: what is
> L191: Headroom has a read-only MCP server, so an agent such as Claude Code, Codex or Cursor can ask about your allowance

## 星数曲线

```mermaid
xychart-beta
    title "amitray007/headroom 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-07", "2026-12-23"]
    y-axis "stars" 84 --> 92
    line [85, 86, 87, 88, 90, 91]
```

2026-11-24 85 → 2026-12-23 91（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9083b5218814` · [字段定义](../../DATASET.md)*
