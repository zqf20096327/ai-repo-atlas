# FiredMosquito831/my-claude-code

⭐ 20 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/FiredMosquito831/my-claude-code) · [官网](https://myclaudecode.danubelabs.net/) · 个人维护

**本地多提供商 LLM 代理与模型路由控制面，服务编码 agent**

MCC 在本机运行一个 LLM 网关/代理/模型路由层：Claude Code、Codex、OpenCode、Gemini CLI 等多个编码 agent 指向同一地址，共享路由分层与 fallback 链、凭据轮换与健康检查、推理控制、web 搜索工具代理、成本溯源与完整请求日志，并提供本地管理仪表盘。完全本地运行、无遥测，密钥集中在一个自有 .env。安装通过 npm/PyPI/平台安装包/脚本一行命令完成，安装器会自备 uv 与 Python 3.14；不支持安装第三方 agent 本身。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 提供商统一代理，支持分层路由与 fallback 链
- 凭据轮换与健康检查、成本溯源、完整请求日志
- 提供 Web 管理仪表盘（127.0.0.1:8082/admin）
- 多平台安装包与 npm/PyPI 安装，SHA-256 校验

## 适用场景

- 让多个编码 agent 共享一套模型配置与凭据
- 在 Claude Code 中切换云端、订阅或本地模型
- 集中追踪各 agent 的模型调用成本与请求日志

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A local multi-provider LLM proxy, model router and control plane for AI coding agents.** Claude Code, Codex, OpenC
> L92: **MCC is a local LLM gateway, proxy and model router for AI coding agents.** Instead of configuring providers, API 
> L98: - a **Claude Code proxy and router**, sending Anthropic Messages traffic to cloud, subscription or local models;

## 星数曲线

```mermaid
xychart-beta
    title "FiredMosquito831/my-claude-code 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-10", "2026-12-22"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 19, 20, 20]
```

2026-11-23 16 → 2026-12-22 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `00990ab99112` · [字段定义](../../DATASET.md)*
