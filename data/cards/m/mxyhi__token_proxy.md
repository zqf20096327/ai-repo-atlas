# mxyhi/token_proxy

⭐ 95 · Go · MIT · 推送 2026-12-02 · [GitHub](https://github.com/mxyhi/token_proxy) · 个人维护 · 中文 README

**本地 AI API 网关：统一池化多订阅与密钥供各 agent 使用**

基于 yetone/magpie 的本地网关应用，将用户已付费的多个订阅与 API 密钥汇聚为一处，供 Claude Code、Codex 等众多编码 agent 共享使用；在 127.0.0.1:9208 提供 OpenAI Chat/Responses、Anthropic Messages、Gemini 四种协议并相互转换（含流式、工具调用、推理）。提供基于账户额度与路由组的负载均衡与故障转移、CLI 一键接入、本地密钥脱敏、SQLite 计数等。发布 macOS/Windows/Linux 安装包，macOS 包未经签名公证；Docker/Nix 指引属上游官方版，本分支不提供。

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

- 本地网关支持 OpenAI/Anthropic/Gemini 协议互转，含流式与工具调用
- 路由组提供 smart/order/rotate/usage/pace 五种调度模式与故障转移
- 本地隐私脱敏：密钥/邮箱等在请求前替换为占位符、回复中还原
- CLI 一键为 Claude Code/Codex 等配置模型（token-proxy claude/codex）

## 适用场景

- 把 ChatGPT Pro 订阅池化给 Claude Code 使用，或反之
- 多账户额度用尽自动切换下一个账户或模型
- 在本地遮蔽提示词中的密钥与密码后再发给供应商
- 通过一条命令切换多个 agent 各自使用的模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L43: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L93: The gateway at `127.0.0.1:9208` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L145: ### Routing groups

## 星数曲线

```mermaid
xychart-beta
    title "mxyhi/token_proxy 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-11-13", "2026-12-03", "2026-12-05"]
    y-axis "stars" 92 --> 96
    line [94, 93, 94, 95, 95]
```

2026-11-02 94 → 2026-12-05 95（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `bc716514008f` · [字段定义](../../DATASET.md)*
