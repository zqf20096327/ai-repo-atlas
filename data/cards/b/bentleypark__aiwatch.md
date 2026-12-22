# bentleypark/aiwatch

⭐ 33 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/bentleypark/aiwatch) · [官网](https://ai-watch.dev/) · 个人维护

**AI 服务实时状态监控仪表盘：追踪 56 项服务的可用性、延迟与事故**

面向 AI 服务使用者的监控仪表盘：聚合 56 项 AI 服务的状态页、直接探测 RTT 与事故记录，按 LLM API、编码代理、语音、推理基础设施等类别组织；自行按加权公式从供应商公开记录计算 30 天正常运行率与综合可靠性评分（AIWatch Score）。技术栈为 React 前端 + Cloudflare Workers 后端 + KV 缓存，部署需 Node.js 24 与 Cloudflare 账户，另有浏览器扩展与 Claude Code 插件。事故分析功能依赖 ANTHROPIC_API_KEY（Beta）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监控 56 项 AI 服务，覆盖 16 家 LLM API 供应商及语音、搜索、观测等类别
- 基于供应商公开记录自算 30 天加权 uptime 与 AIWatch Score 评分
- 直接端点探测 RTT 与降级检测，并用状态页交叉验证防误报
- 提供公开 REST API、RSS 订阅、Discord/Slack 告警与 SVG 状态徽章

## 适用场景

- 选型时查看各 AI 服务商的历史稳定性与事故记录
- 用 Discord webhook 接收所用 AI 服务的降级/宕机通知
- 在自己的文档或 README 中嵌入 AI 服务实时状态徽章
- 通过公开 API 拉取 AI 服务状态数据做二次开发

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L17: Real-time monitoring dashboard for **AI services** — track status, latency, uptime, and incidents across major AI p
> L42: - **Uptime** — 30-day uptime **computed by AIWatch** from each provider's own published records, rather than copied
> L51: - **AIWatch Score** — Composite reliability score combining uptime, incidents, recovery time, and probe-based respo

## 星数曲线

```mermaid
xychart-beta
    title "bentleypark/aiwatch 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-22"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-23 32 → 2026-12-22 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `acb28afebb09` · [字段定义](../../DATASET.md)*
