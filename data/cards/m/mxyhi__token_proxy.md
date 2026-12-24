# mxyhi/token_proxy

⭐ 96 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mxyhi/token_proxy) · 个人维护 · 中文 README

**本地 AI API 网关：把多个订阅与密钥池化给各编码 Agent 共用**

基于 yetone/magpie 分支的桌面应用与本地网关，监听 127.0.0.1:9208，支持 OpenAI Chat、OpenAI Responses、Anthropic Messages 和 Gemini 四种协议并互相转换（含流式、工具调用与推理）。将用户的 API key、订阅账号与本地模型统一池化，通过路由组在配额耗尽时切换账号或模型，并在本机改写各 Agent 的配置文件以切换模型。附带隐私遮蔽功能（默认关闭）、SQLite 计数、插件机制与一键配置 Claude Code/Codex。提供 macOS/Windows/Linux 安装包；Linux 需 GTK 3 与 WebKitGTK 4.1。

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

- 本地网关支持 OpenAI Chat / Responses、Anthropic Messages、Gemini 协议互转
- 订阅账号池化与 failover：多账号/路由组在配额耗尽时自动接管
- 隐私遮蔽：规则加本机模型识别密钥/邮箱等，请求发出前替换、回复中还原
- smart/order/rotate/usage/pace 五种路由模式与意图路由

## 适用场景

- 让 Claude Code 使用 ChatGPT 订阅里的模型，或 Codex 使用 Claude 订阅
- 为多个编码 Agent 统一管理 API key、订阅与本地模型
- 多个账号/供应商之间做配额轮换与故障转移
- 在本机对提示中的密钥与个人数据做遮蔽后再发往供应商

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L43: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L93: The gateway at `127.0.0.1:9208` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L145: ### Routing groups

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bb3bf9a81fe2` · [字段定义](../../DATASET.md)*
