# FiredMosquito831/my-claude-code

⭐ 20 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/FiredMosquito831/my-claude-code) · [官网](https://myclaudecode.danubelabs.net/) · 个人维护

**本地 LLM 网关与模型路由器：为编码代理统一管理多提供商接入**

MCC 运行在本机，作为 AI 编码代理（Claude Code、Codex、OpenCode、Gemini CLI 等）前面的代理与控制平面：多个工具指向同一本地地址，共享路由分层与 fallback 链、凭据轮换与健康检查、web 搜索工具代理、带来源的成本记录与请求日志。完全本地运行、无遥测，密钥保存在用户自己的 .env。提供 Windows/macOS/Linux 桌面应用与服务器脚本、npm/npx、PyPI 多种安装路径，要求 Python 3.14（安装器经 uv 自动配置）。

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

- 60+ 提供商接入，路由分层与 fallback 链
- 凭据轮换与健康检查、带来源的成本追踪与完整请求日志
- 20+ 编码代理客户端经同一地址接入，一个控制面板管理
- 完全本地运行，无遥测，支持 SHA-256 校验安装

## 适用场景

- 让 Claude Code 在多个云/订阅/本地模型间自动回退路由
- 多个编码工具共享一套 API key 与模型配置
- 统一追踪各代理的 token 花费与请求日志

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A local multi-provider LLM proxy, model router and control plane for AI coding agents.** Claude Code, Codex, OpenC
> L92: **MCC is a local LLM gateway, proxy and model router for AI coding agents.** Instead of configuring providers, API 
> L98: - a **Claude Code proxy and router**, sending Anthropic Messages traffic to cloud, subscription or local models;

## 星数曲线

```mermaid
xychart-beta
    title "FiredMosquito831/my-claude-code 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-31"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-01 19 → 2026-12-31 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `98caee9acd9b` · [字段定义](../../DATASET.md)*
