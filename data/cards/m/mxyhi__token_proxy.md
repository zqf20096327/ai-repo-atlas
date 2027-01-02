# mxyhi/token_proxy

⭐ 97 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mxyhi/token_proxy) · 个人维护 · 中文 README

**本地 AI API 网关：把你的多个订阅与密钥池化给所有 agent**

基于 yetone/magpie 的本地网关应用，在 127.0.0.1:9208 提供 OpenAI Chat、OpenAI Responses、Anthropic Messages 与 Gemini 四种 API 并可互转（含流式、工具调用、推理）。用户把已付费的订阅账号、API key、本地模型统一接入，通过路由组按配额与优先级在账号/模型间故障转移，并为各 agent 改写配置文件。附带隐私脱敏（本机掩码占位符）、订阅账号发现、MCP/memory 共享库与 CLI（tpx）。发布 macOS/Windows/Linux 安装包，Linux 需 GTK 3 与 WebKitGTK；本分支不发布 Docker/Nix/Termux 发行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单端口本地网关翻译 OpenAI/Anthropic/Gemini/Responses 四种 API 格式
- 路由组在多账号、多模型间按 smart/order 策略故障转移
- 本机隐私掩码：密钥/邮箱等在请求发出前替换为占位符并在回复中还原
- 为 Claude Code、Codex 等 90+ agent 一键改写配置并共享 memory/skills/MCP

## 适用场景

- 把 ChatGPT Pro、Claude Max、GLM Coding Plan 等订阅池化给任意 agent 使用
- 某个订阅配额用尽时自动切换到下一账号或模型
- 在不泄露本机密钥的前提下让 agent 访问云端模型
- 用一个工具集中管理分散在各 agent 的模型、密钥与 base URL

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L42: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L93: The gateway at `127.0.0.1:9208` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L95:  How magpie fits together: your agents send requests to the magpie gateway at 127.0.0.1:9208, which routes them thr

## 星数曲线

```mermaid
xychart-beta
    title "mxyhi/token_proxy 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-23", "2027-01-02"]
    y-axis "stars" 94 --> 97
    line [95, 96, 96]
```

2026-12-03 95 → 2027-01-02 96（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `56ca2d425b42` · [字段定义](../../DATASET.md)*
