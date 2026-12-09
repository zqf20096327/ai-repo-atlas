# bentleypark/aiwatch

⭐ 33 · TypeScript · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/bentleypark/aiwatch) · [官网](https://ai-watch.dev/) · 个人维护

**监控 50 个 AI 服务状态的实时仪表盘**

基于 React + Cloudflare Workers 构建的 AI 服务监控仪表盘：聚合 Claude、OpenAI、Gemini、GitHub Copilot 等 50 个服务的状态、延迟、事件与 30 天可用率。可用率按加权公式自行计算而非照抄厂商页面；提供 RTT 直接探测、组件级状态、Discord/Slack/RSS 告警、AIWatch Score 可靠性评分、公开 API v1 与 SVG 状态徽章。事故分析集成 AI 自动分析（可选，需 Anthropic API key），另有浏览器扩展与 Claude Code 插件。AGPL-3.0 许可。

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

- 聚合 50 个 AI 服务（LLM API、编码代理、语音、推理基础设施等类别）的状态与事件
- 自行加权计算 30 天可用率，与厂商公布百分比可不同
- 直接探测端点 RTT 并跟踪延迟退化（含状态页交叉验证防误报）
- 公开 API v1（免认证、60 req/min）与实时 SVG 状态徽章

## 适用场景

- 调用多家 AI API 前查看各服务当前状态与延迟
- 通过 Discord/Slack 接收所用 AI 服务的事故告警
- 在项目 README 中嵌入 AI 服务实时状态徽章
- 用公开 API 拉取 AI 服务可用率做内部报表

## 场景标签

 · 领域:开发者工具/监控

## 证据(README 行号)

> L17: Real-time monitoring dashboard for **AI services** — track status, latency, uptime, and incidents across major AI p
> L62: - **Claude Code plugin (Beta)** — a background outage monitor that notifies you the moment an upstream AI service g
> L170: |Alerts|Discord Webhook (Worker proxy) · Slack via native `/feed` RSS · RSS feeds|

## 星数曲线

```mermaid
xychart-beta
    title "bentleypark/aiwatch 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-12-04", "2026-12-09"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-10 32 → 2026-12-09 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `47b00010f2f9` · [字段定义](../../DATASET.md)*
