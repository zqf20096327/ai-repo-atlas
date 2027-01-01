# mxyhi/token_proxy

⭐ 96 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mxyhi/token_proxy) · 个人维护 · 中文 README

**本地 AI API 网关：让多个 agent 共享所有已购订阅与密钥**

基于 yetone/magpie 分支的本地 API 网关应用（Tauri 构建，命令 tpx），运行在 127.0.0.1:9208，支持 OpenAI Chat/Responses、Anthropic Messages 与 Gemini 格式并互相转换（含流式、工具调用、推理）。将用户已订阅的 Claude/ChatGPT/Copilot/Gemini/Grok 等订阅与 API key 汇入统一网关，供任意 agent 使用；提供按额度与优先级的故障转移与路由组、请求前的隐私掩码、订阅账号发现、每键代理、配置目录 ~/.config/token-proxy-magpie。提供 macOS/Windows/Linux 安装包，支持应用内校验构建证明的自动更新。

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

- 本地网关 127.0.0.1:9208 支持四种 API 格式互转，含流式/工具调用/推理
- 路由组在多个 key 与账号间做故障转移与额度调度
- 请求离开本机前的密钥/邮箱/令牌隐私掩码，默认关闭、内存持有
- 一键配置 Claude Code / Codex 等 agent，并管理记忆、技能与 MCP 服务器

## 适用场景

- 我买了多个订阅，想让每个 agent 都能用上全部套餐
- 一个账号额度耗尽时自动切到下一个，agent 不报错
- 想让发送给厂商的提示词中的密钥和敏感信息先在本机掩码

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L42: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L93: The gateway at `127.0.0.1:9208` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L95:  How magpie fits together: your agents send requests to the magpie gateway at 127.0.0.1:9208, which routes them thr

## 星数曲线

```mermaid
xychart-beta
    title "mxyhi/token_proxy 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-23", "2027-01-01"]
    y-axis "stars" 93 --> 97
    line [94, 95, 96, 96]
```

2026-12-02 94 → 2027-01-01 96（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ee322b20d81f` · [字段定义](../../DATASET.md)*
