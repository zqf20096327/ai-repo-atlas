# mxyhi/token_proxy

⭐ 94 · Go · MIT · 推送 2026-11-27 · [GitHub](https://github.com/mxyhi/token_proxy) · 个人维护 · 中文 README

**本地 AI API 网关：统一池化多订阅账号供各 agent 使用**

基于 yetone/magpie 的分支项目，在本地运行 API 网关，把用户付费的 Claude、ChatGPT、Copilot、Gemini、Grok 等订阅账号与 API key 汇入统一池，供 70 多个 AI agent 工具使用；网关监听 127.0.0.1:9208，支持 OpenAI Chat/Responses、Anthropic Messages、Gemini 四种协议互转（含流式、工具调用）。提供基于配额的故障切换与五种路由组策略、订阅账号发现、可选的本地隐私掩码（规则+本地模型）、token 用量 SQLite 计数。提供 macOS/Windows/Linux 安装包，预发布版未做 Apple 签名/公证。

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

- 本地网关支持四种 API 协议互转（含流式、工具调用、reasoning）
- 路由组五种模式（smart/order/rotate/usage/pace）实现配额故障切换
- 本地隐私掩码：规则+1.6GB 本地模型识别敏感值，出机前替换、回包还原
- 一键为 Claude Code / Codex 等 agent 改写配置切换模型

## 适用场景

- 多个付费订阅账号打通给所有 agent 使用，配额耗尽自动切换
- 在 Claude Code 上使用 ChatGPT 订阅、在 Codex 上使用 Claude 订阅
- 把密钥等敏感信息在本地掩码后再发给厂商
- 同一 agent 在多模型/多 provider 间切换而无需手改配置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L43: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L93: The gateway at `127.0.0.1:9208` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates

## 星数曲线

```mermaid
xychart-beta
    title "mxyhi/token_proxy 星数(近 4 点)"
    x-axis ["2026-10-26", "2026-11-10", "2026-11-13", "2026-11-28"]
    y-axis "stars" 92 --> 95
    line [94, 93, 94, 94]
```

2026-10-26 94 → 2026-11-28 94（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `64b13285a043` · [字段定义](../../DATASET.md)*
