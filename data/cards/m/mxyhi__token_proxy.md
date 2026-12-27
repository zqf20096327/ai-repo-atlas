# mxyhi/token_proxy

⭐ 96 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/mxyhi/token_proxy) · 个人维护 · 中文 README

**本地 AI API 网关：让任意 agent 共用你所有订阅与 API key**

TPX 是基于 yetone/magpie 的本地网关桌面应用（macOS/Windows/Linux 安装包），在 127.0.0.1:9208 上支持 OpenAI Chat、OpenAI Responses、Anthropic Messages 与 Gemini 四种协议并互相转换。把 Claude/ChatGPT/Copilot/Gemini/Grok 订阅、按量 key 与本地模型汇入一个池，供 Claude Code、Codex 等百余个 agent 使用；提供 smart/order/rotate/usage/pace 五种路由组模式、配额耗尽自动切换、本地隐私脱敏（默认关闭）、SQLite 记账，以及订阅发现和一键接入 Claude Code/Codex。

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

- 本地网关统一四种 API 协议并在其间转换（含流式、工具调用、推理）
- 路由组五种模式（smart/order/rotate/usage/pace），配额耗尽自动切换
- 本地隐私脱敏：密钥/密码/邮箱在请求离开本机前替换占位符
- CLI 与图形界面双入口，支持百余个 agent 的一键接入与配置改写

## 适用场景

- 让 Claude Code 使用 ChatGPT 订阅，或让 Codex 使用 Claude 订阅
- 多个订阅账号之间自动故障转移，agent 不再看到配额报错
- 把密钥脱敏后再发给厂商，保护本机文件里的敏感值

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L42: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L92: The gateway at `127.0.0.1:9208` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L94:  How magpie fits together: your agents send requests to the magpie gateway at 127.0.0.1:9208, which routes them thr

## 星数曲线

```mermaid
xychart-beta
    title "mxyhi/token_proxy 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-23", "2026-12-27"]
    y-axis "stars" 93 --> 97
    line [94, 95, 96, 96]
```

2026-11-28 94 → 2026-12-27 96（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `558a076f7d9f` · [字段定义](../../DATASET.md)*
