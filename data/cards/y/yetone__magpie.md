# yetone/magpie

⭐ 50,212 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把已购各 AI 订阅汇成本地网关池，供任意 agent 使用**

本地网关应用：将用户购买的 Claude/ChatGPT/Copilot 等订阅与各家 API key、本地模型汇入 127.0.0.1:3425 的统一网关，改写各 agent 配置文件中的关键项使其互用；配额用尽时按路由组（smart/order/rotate/usage/pace 五种模式）自动切换账号或模型。提供菜单栏应用、窗口、TUI、Web UI、CLI，支持本地脱敏（密钥/邮箱在请求发出前替换为占位符，回复中还原，默认关闭）。适用于同时使用多个 agent、多个提供方或多个账号的用户；单一 agent 单账号场景 README 明示无需使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 89,126 位贡献者
- 涨星:近 1 天 **+1,002**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX / ANDROID / WEB · 协议:MCP / OLLAMA

## 能力要点

- 本地网关 127.0.0.1:3425 支持 OpenAI Chat/Responses、Anthropic Messages、Gemini 协议互译，含流式、工具调用与推理
- 路由组五种调度模式（smart/order/rotate/usage/pace），账号配额耗尽自动接管
- 本地脱敏：密钥/令牌/邮箱在出机前替换占位符，回复流与工具参数中还原，值仅存内存
- 订阅发现读取本机 agent 登录态与系统钥匙串，可整体关闭或按次关闭

## 适用场景

- 把 ChatGPT Pro 订阅的模型接入 Claude Code 使用
- 多账号轮换避免单个订阅配额中断
- 对发往云端的 prompt 中密钥与个人数据做本地脱敏

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L31: - **Keep going when a quota runs out**: a provider's next account takes over, and a routing group moves on to anoth
> L79:  How magpie fits together: your agents send requests to the magpie gateway at 127.0.0.1:3425, which routes them thr

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 37923 --> 51329
    line [39040, 39507, 39767, 40014, 40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723, 45983, 46204, 46660, 47322, 47730, 47981, 48182, 48493, 48997, 49261, 49870, 50212]
```

2026-11-20 39,040 → 2026-12-19 50,212（+11,172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e14817ccf5cf` · [字段定义](../../DATASET.md)*
