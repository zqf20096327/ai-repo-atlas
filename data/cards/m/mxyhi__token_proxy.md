# mxyhi/token_proxy

⭐ 96 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mxyhi/token_proxy) · 个人维护 · 中文 README

**本地 AI API 网关：汇聚多个订阅与密钥供各 agent 共用**

运行在本机的 API 网关应用（TPX，基于 yetone/magpie 分支），把用户已付费的各模型订阅与 API key 池化，供 Claude Code、Codex 等约百个 agent 统一调用。网关监听 127.0.0.1:9208，支持 OpenAI Chat/Responses、Anthropic Messages 与 Gemini 格式互转（含流式、工具调用、推理）。关键机制包括多账户故障转移、五种模式的路由分组、隐私脱敏掩码（默认关闭）、token 用量的 SQLite 计数，以及订阅账户读取开关（可经 MAGPIE_NO_ACCOUNTS 关闭）。提供 macOS/Windows/Linux 安装包，macOS 包未做 Apple 签名公证。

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

- 本地网关支持 OpenAI Chat/Responses、Anthropic Messages、Gemini 四种协议互译
- 路由分组提供 smart/order/rotate/usage/pace 五种调度模式与多账户故障转移
- 可选本机隐私掩码：密钥/邮箱等出站前替换、回包还原，并保留审计清单
- 一键为 Claude Code/Codex 等改写配置；CLI 提供 token-proxy 命令

## 适用场景

- 把一个订阅的额度开放给其他 agent 使用
- 多账户/多供应商之间配额耗尽自动切换
- 在本地对发送给厂商的提示词做密钥脱敏

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L42: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L92: The gateway at `127.0.0.1:9208` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L127: > **Presets include** Anthropic · OpenAI · Google Gemini · Google Vertex AI · Amazon Bedrock (runtime and Mantle) 

## 星数曲线

```mermaid
xychart-beta
    title "mxyhi/token_proxy 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-23", "2026-12-25"]
    y-axis "stars" 93 --> 97
    line [94, 95, 96, 96]
```

2026-11-26 94 → 2026-12-25 96（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c3c48c756749` · [字段定义](../../DATASET.md)*
