# mxyhi/token_proxy

⭐ 94 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/mxyhi/token_proxy) · 个人维护 · 中文 README

**本地 AI API 网关：聚合各订阅/密钥供所有 agent 共用**

基于 yetone/magpie 的本地网关应用，将用户已付费的各家订阅与 API key 汇入单一本地网关（127.0.0.1:9208），供 Claude Code、Codex 等 agent 共用；网关在 OpenAI Chat/Responses、Anthropic Messages、Gemini 格式间转换，支持流式、工具调用与推理。提供配额耗尽后的多账户/多模型故障转移（5 种路由模式）、隐私脱敏（本机掩码并在回复中还原）、SQLite 记账、插件系统。提供 macOS/Windows/Linux 安装包，Linux 需 GTK 3 与 WebKitGTK；预发布包未签名公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地网关统一转换 OpenAI Chat/Responses、Anthropic Messages、Gemini 四种 API 格式
- 路由组 5 种模式（smart/order/rotate/usage/pace）与意图路由
- 本机隐私脱敏：规则加本地模型（1.6GB，CPU），占位符在回复中还原
- CLI 与 GUI 双形态，token-proxy provider/claude/codex/plugin 子命令

## 适用场景

- 把多个已付费订阅池化，任意 agent 均可调用
- 某一订阅配额耗尽时自动切换到下一账户或模型
- 发送前在本机掩码密钥、密码等敏感值

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L43: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L93: The gateway at `127.0.0.1:9208` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L95:  How magpie fits together: your agents send requests to the magpie gateway at 127.0.0.1:9208, which routes them thr

## 星数曲线

```mermaid
xychart-beta
    title "mxyhi/token_proxy 星数(近 4 点)"
    x-axis ["2026-10-27", "2026-11-10", "2026-11-13", "2026-11-29"]
    y-axis "stars" 92 --> 95
    line [94, 93, 94, 94]
```

2026-10-27 94 → 2026-11-29 94（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9509000376f1` · [字段定义](../../DATASET.md)*
