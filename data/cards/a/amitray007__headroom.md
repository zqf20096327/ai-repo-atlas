# amitray007/headroom

⭐ 91 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/amitray007/headroom) · [官网](https://headroom.theblank.club) · 个人维护

**自托管仪表盘：汇总各 AI 订阅计划的额度、重置与花费**

Headroom 是自托管仪表盘，为同时付费使用多个 AI 订阅计划（如 Claude、Codex、Cursor、Copilot、Grok）的用户统一展示各账户的额度余量、重置时间与花费。机制：通过各提供商自家 CLI/应用的登录方式（或导入凭证文件）访问私有端点，在后台定时刷新，按接近限额程度排序展示，并提供时间线日历、用量分析与额度预测视图；凭证以加密形式存储在用户自己的服务器上，无托管版本。README 警告使用私有端点可能导致账户被提供商限制或封禁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 7 个提供商，覆盖会话/周限额、积分与按需花费
- Timeline 视图以两周日历展示限额窗口与重置时间
- Forecast 视图预测未来几日剩余额度及重置前耗尽的账户
- 凭证加密存储于自托管服务器，令牌不出本机

## 适用场景

- 同时付费多个 AI 订阅计划时统一查看额度与花费
- 任务中途因额度耗尽失败前提前切换账户
- 分析各账户额度的实际利用与浪费情况

## 场景标签

 · 领域:AI 工具/用量监控

## 证据(README 行号)

> L7: Self-hosted dashboard for Claude, Codex, Cursor, Copilot, Grok, Antigravity and Vercel AI Gateway.
> L24: Headroom signs in to each account once, refreshes them in the background, and shows everything on one page: what is
> L32: ## Supported providers

## 星数曲线

```mermaid
xychart-beta
    title "amitray007/headroom 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-07", "2026-12-23", "2026-12-27"]
    y-axis "stars" 86 --> 92
    line [87, 88, 90, 91, 91]
```

2026-11-28 87 → 2026-12-27 91（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c7035c135f99` · [字段定义](../../DATASET.md)*
