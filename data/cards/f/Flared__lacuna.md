# Flared/lacuna

⭐ 10 · Rust · MIT · 推送 2026-09-09 · [GitHub](https://github.com/Flared/lacuna) · 组织维护

**面向团队的 Tailscale 部署型 AI 供应商 API 网关**

开源的 AI 供应商 API 网关，部署在 Tailscale tailnet 中，使成员无需分发 API key 即可访问 AI API。机制包括：按调用端点自动路由到首个兼容供应商（如 /v1/chat/completions 路由到 OpenAI 兼容后端）、按供应商专属基础 URL 定向路由、基于 Tailscale application capabilities 的用户级细粒度权限控制（含模型 glob 匹配与上游重写）、Prometheus 指标（含按用户统计）及展示已配置供应商的最小 Web 界面。通过 JSON 配置文件定义供应商，支持环境变量替换，提供 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI、Anthropic、Bedrock、Gemini 供应商
- 按端点自动路由到首个 OpenAI 兼容供应商
- 基于 Tailscale application capabilities 的用户/模型细粒度授权与上游重写
- 在 /metrics 暴露 Prometheus 指标（含按用户指标）

## 适用场景

- 向 tailnet 成员开放 AI API 访问而不分发 API key
- 集中管控不同用户可访问的供应商与模型
- 用 Prometheus 监控团队 AI API 用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Lacuna is a free and open-source API gateway for AI providers.
> L6: It is meant to be deployed in Tailscale to grant AI API access to your tailnet members without having to distribute 
> L10: - **Supported Providers**: OpenAI, Anthropic, Bedrock, Gemini.

## 星数曲线

```mermaid
xychart-beta
    title "Flared/lacuna 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `55ca5df0ea1b` · [字段定义](../../DATASET.md)*
