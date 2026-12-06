# mxyhi/token_proxy

⭐ 95 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/mxyhi/token_proxy) · 个人维护 · 中文 README

**给多 agent 用户聚合多个 AI 订阅与密钥的本地 API 网关**

基于 yetone/magpie 分支的桌面应用（Rust/Go，GUI 为 Tauri），在 127.0.0.1:9208 运行本地网关，讲 OpenAI Chat、OpenAI Responses、Anthropic Messages 与 Gemini 四种协议并互相转换。把用户付费的订阅（Claude、ChatGPT、Copilot、Gemini、Grok 等）与按量密钥汇入统一池，供各 agent 共用；提供 smart/order/rotate/usage/pace 五种路由组模式、配额耗尽自动切换、CLI 一键接入 Claude Code/Codex、本地脱敏与 SQLite 计数。需 macOS/Windows/Linux 安装包，Linux 依赖 GTK 3 与 WebKitGTK 4.1，未做 Apple 签名公证。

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

- 本地网关统一四种 API 协议并互转（含流式、工具调用、推理）
- 订阅共享与多账号 failover：一个计划的额度可被其他 agent 使用
- 五种路由组模式与意图路由，按用量/续期等策略分配请求
- 本地隐私脱敏：密钥/邮箱等在本机替换为占位符，回包还原

## 适用场景

- 同时使用 Claude Code、Codex 等多个 agent，想让它们共享全部已购额度
- 一个订阅配额用尽时自动切换到下一个账号或模型
- 在本地汇总管理多家厂商的 API key 与订阅

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L43: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L93: The gateway at `127.0.0.1:9208` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L128: > **Presets include** Anthropic · OpenAI · Google Gemini · Google Vertex AI · Amazon Bedrock (runtime and Mantle) 

## 星数曲线

```mermaid
xychart-beta
    title "mxyhi/token_proxy 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-10", "2026-11-13", "2026-12-03", "2026-12-06"]
    y-axis "stars" 92 --> 96
    line [94, 93, 94, 95, 95]
```

2026-11-06 94 → 2026-12-06 95（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1a4f3d55e6d1` · [字段定义](../../DATASET.md)*
