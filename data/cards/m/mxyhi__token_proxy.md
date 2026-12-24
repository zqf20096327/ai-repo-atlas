# mxyhi/token_proxy

⭐ 96 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mxyhi/token_proxy) · 个人维护 · 中文 README

**本地 AI API 网关：聚合多个订阅与密钥供各 agent 共用**

基于 yetone/magpie 的分支，以本地网关（127.0.0.1:9208）形式运行，讲 OpenAI Chat、OpenAI Responses、Anthropic Messages 与 Gemini 协议并在其间转换（含流式、工具调用与推理）。用户把已付费的订阅与 API key 池化到一个应用中，任意 agent 可通过改写其配置选用任一模型；支持按 smart/order/rotate/usage/pace 模式的路由组故障转移，默认关闭的本机隐私脱敏可在请求发出前掩蔽密钥与个人信息。面向使用多个 agent/供应商/账号的开发者。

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

- 本地网关翻译四种 API 协议（含流式/工具调用/推理）
- 订阅与 key 池化，配额耗尽自动切换下一账号或模型
- smart/order/rotate/usage/pace 五种路由组模式
- 默认关闭的本地隐私脱敏，占位符可逆且仅存内存

## 适用场景

- 在 Claude Code 上使用 ChatGPT Pro 的订阅额度
- 多账号配额轮换，agent 不再看到限流错误
- 让多个编码 agent 共用一份密钥池与模型列表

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
    x-axis ["2026-11-25", "2026-12-03", "2026-12-23", "2026-12-24"]
    y-axis "stars" 93 --> 97
    line [94, 95, 96, 96]
```

2026-11-25 94 → 2026-12-24 96（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2562a38382c9` · [字段定义](../../DATASET.md)*
