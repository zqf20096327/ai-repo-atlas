# dvarahq/dvara-ai-gateway

⭐ 10 · Java · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/dvarahq/dvara-ai-gateway) · [官网](https://dvarahq.com) · 组织维护

**开源 LLM 网关：策略、PII 脱敏、护栏与审计日志**

位于应用与模型提供商之间的 OpenAI 兼容网关：应用将 base URL 指向网关即可，每个请求依次经过策略、PII 检测与脱敏、护栏与限流，并生成 HMAC 链式防篡改审计日志。提供 15 家提供商统一接入、按模型前缀路由、重试/熔断/故障转移、流式与图像/语音/搜索/视频端点。以 Docker 镜像或 JDK 25 上的 jar 发布，Apache-2.0；完整的运行时 AI 治理平台（工具调用与 agent 流量治理、控制台）为商业部分，不在本仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 策略即代码、PII 脱敏、护栏与限流的请求入口治理
- HMAC 链式审计日志及离线校验器
- OpenAI 兼容 API 统一接入 15 家提供商，支持路由/重试/熔断
- 同时提供 Anthropic Messages 与 Gemini generateContent API

## 适用场景

- 企业内为 LLM 调用统一加策略、脱敏与审计
- 让 Claude Code、Codex CLI、Gemini CLI 指向同一网关
- 多提供商间做金丝雀与加权分流
- 本地离线校验审计日志是否被篡改

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source, OpenAI-compatible gateway that governs every model call.
> L21: DVARA sits between your application and its model providers. Your application points its OpenAI
> L120: - **One API, 15 providers**, with routing by model prefix, round-robin, weighted split or canary.

## 星数曲线

```mermaid
xychart-beta
    title "dvarahq/dvara-ai-gateway 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `cf96f69763a5` · [字段定义](../../DATASET.md)*
