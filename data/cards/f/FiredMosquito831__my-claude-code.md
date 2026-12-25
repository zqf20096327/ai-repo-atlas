# FiredMosquito831/my-claude-code

⭐ 20 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/FiredMosquito831/my-claude-code) · [官网](https://myclaudecode.danubelabs.net/) · 个人维护

**本地 LLM 网关与模型路由器，统一管理编码 agent 的多模型接入**

在本机运行的 LLM 代理、模型路由与控制平面：Claude Code、Codex、OpenCode、Gemini CLI 等 60 家 provider 之前的统一入口，提供带 fallback 链的路由分层、密钥轮换与健康检查、推理控制、视觉适配、web 搜索代理、成本溯源与完整请求日志，并配 Web 控制台。支持 npm/npx/PyPI/安装脚本与 Windows/macOS/Linux 桌面应用多条安装路径，要求 Python 3.14（脚本会经 uv 自动安装）。AGPL v3 或商业许可。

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

- 多 provider 统一代理与 fallback 路由链，60 个 provider
- 密钥轮换与健康检查、成本溯源与完整请求日志
- 带 Web 控制台（127.0.0.1:8082/admin），本机运行、无遥测
- 提供 npm/npx/PyPI/一键脚本与三平台桌面应用安装

## 适用场景

- 让多个编码 agent 共享一套模型、密钥与 fallback 配置
- 把 Anthropic Messages 流量路由到云端、订阅或本地模型
- 集中追踪各 agent 调用的模型成本与来源

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L1: My Claude Code — a local LLM proxy and model router for AI coding agents
> L5: **A local multi-provider LLM proxy, model router and control plane for AI coding agents.** Claude Code, Codex, OpenC
> L92: **MCC is a local LLM gateway, proxy and model router for AI coding agents.** Instead of configuring providers, API 

## 星数曲线

```mermaid
xychart-beta
    title "FiredMosquito831/my-claude-code 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-10", "2026-12-25"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-26 18 → 2026-12-25 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `af3afa57c06f` · [字段定义](../../DATASET.md)*
