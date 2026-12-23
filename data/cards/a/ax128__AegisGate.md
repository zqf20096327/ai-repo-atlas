# ax128/AegisGate

⭐ 77 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ax128/AegisGate) · [官网](https://github.com/ax128/AegisGate) · 个人维护 · 中文 README

**给 LLM API 流量做安全过滤的自托管网关代理**

自托管的管道式安全代理，部署在 AI 应用/Agent 与上游 LLM 之间：请求侧执行 PII 脱敏（50+ 模式类别）、提示注入多层检测（正则、可选语义复核、Unicode/编码攻击）、危险命令拦截；响应侧按可配置安全等级对高风险输出做脱敏或整条阻断，流式响应可中途终止。提供 OpenAI 兼容与 Anthropic Messages 路由、协议互转、基于 token 的多上游路由、内置 Web 管理控制台与审计日志。核心过滤本地运行，语义复核为可选外置服务。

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

- 请求/响应双侧过滤：PII 脱敏、注入检测、输出净化、风险打分
- OpenAI 兼容 + Anthropic Messages 路由，支持协议互转的 compat 模式
- 基于 token 的多上游路由与白名单控制，内置 Web 管理控制台与审计检索
- 基线防护本地运行，语义复核为灰区分级触发的可选项

## 适用场景

- 防止 API key、内部 URL 等敏感数据经 LLM 请求外泄
- 为多个 AI Agent 统一拦截提示注入攻击
- 集中管理安全策略而非在各应用内重复实现
- 对 LLM 交互做结构化日志与风险审计

## 场景标签

`网络安全` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Open-source security gateway for LLM API calls** — sits between your AI agents/apps and upstream LLM providers, en
> L9: AegisGate is a self-hosted, pipeline-based security proxy designed to protect LLM API traffic. Point your applicatio
> L19: - **Token-Based Routing** — Route requests to multiple upstream providers through a single gateway with per-token u

## 星数曲线

```mermaid
xychart-beta
    title "ax128/AegisGate 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-23"]
    y-axis "stars" 72 --> 78
    line [73, 74, 75, 76, 77, 77]
```

2026-11-24 73 → 2026-12-23 77（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `79f3ae7cd240` · [字段定义](../../DATASET.md)*
