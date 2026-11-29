# amitray007/headroom

⭐ 88 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/amitray007/headroom) · [官网](https://headroom.theblank.club) · 个人维护

**自托管仪表盘：汇总多个 AI 订阅账户的额度、重置与支出**

自托管的 Web 仪表盘，聚合 Claude、Codex、Cursor、Copilot、Grok、Antigravity、Vercel AI Gateway 七类订阅账户的用量数据：一次性登录各账户后由后台调度器经 HTTPS 刷新，展示会话/周额度、信用余额、重置时间线与统一货币的支出，并支持 Telegram 通知、webhook 告警与银行化重置等自动化操作。凭据以 AES-256-GCM 加密存于本地，仅单所有者账户，不发送模型请求，默认只读。提供安装脚本、Homebrew、npx/bunx/uvx/pipx、Docker 与源码构建多种安装方式。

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

- 一次登录聚合七个提供商的多账户额度、重置与支出视图
- 后台调度器刷新令牌并保留 90 天历史，监控默认只读
- 凭据 AES-256-GCM 加密，主密钥不入库，支持 passkeys 与隐私模式
- 提供只读 MCP server，供 Claude Code/Codex/Cursor 等 agent 查询额度

## 适用场景

- 同时持有多个 AI 订阅账户时统一查看剩余额度与重置时间
- 按剩余空间比较同提供商的多个账户并选择下一个使用的账户
- 设置额度告警与支出预算，通过 Telegram 或 webhook 接收通知

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L7: Self-hosted dashboard for Claude, Codex, Cursor, Copilot, Grok, Antigravity and Vercel AI Gateway.
> L66: ## Supported providers
> L191: Headroom has a read-only MCP server, so an agent such as Claude Code, Codex or Cursor can ask about your allowance

## 星数曲线

```mermaid
xychart-beta
    title "amitray007/headroom 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-29"]
    y-axis "stars" 76 --> 89
    line [77, 78, 77, 83, 84, 85, 86, 87, 88]
```

2026-10-27 77 → 2026-11-29 88（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f1ff52545360` · [字段定义](../../DATASET.md)*
