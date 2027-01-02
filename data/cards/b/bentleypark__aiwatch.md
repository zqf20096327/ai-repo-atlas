# bentleypark/aiwatch

⭐ 33 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/bentleypark/aiwatch) · [官网](https://ai-watch.dev/) · 个人维护

**监控 56 个 AI 服务的实时状态/延迟看板，供开发者查看服务可用性**

基于 React 与 Cloudflare Workers 构建的 AI 服务监控看板，追踪各服务商状态、延迟 RTT、30 天正常运行时间与事故历史，按 LLM API、编码代理、语音、推理基础设施等类别组织 56 个服务。正常运行时间由自身公式从服务商公开记录计算而非直接抄取；AIWatch Score 综合多项指标给出可靠性排名。支持 Discord/Slack 告警、RSS、公共 API v1、SVG 状态徽章、浏览器扩展与 Claude Code 插件。事故分析功能使用 Gemma 与 Claude Sonnet（可选密钥）。部署需 Cloudflare 账户。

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

- 监控 56 个 AI 服务的状态、延迟 RTT、30 天 uptime 与事故历史
- AIWatch Score 综合可靠性排名与自定义加权 uptime 计算
- Discord/Slack/RSS 告警、公共 API v1 与 SVG 状态徽章
- 浏览器扩展（Claude 状态）与 Claude Code 故障监控插件

## 适用场景

- 查看所依赖的 AI API 当前是否降级或宕机
- 为项目 README 嵌入 AI 服务的实时状态徽章
- 通过公共 API 拉取服务状态做告警集成
- 在 Discord 接收 AI 服务事故的每周简报

## 场景标签

 · 领域:AI 基础设施/监控

## 证据(README 行号)

> L17: Real-time monitoring dashboard for **AI services** — track status, latency, uptime, and incidents across major AI p
> L51: - **AIWatch Score** — Composite reliability score combining uptime, incidents, recovery time, and probe-based respo
> L66: - **Status page cross-validation** — Probe RTT + platform quorum + metastatuspage monitoring to prevent false posit

## 星数曲线

```mermaid
xychart-beta
    title "bentleypark/aiwatch 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-04 33 → 2027-01-02 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `38fc9eeaa1cc` · [字段定义](../../DATASET.md)*
