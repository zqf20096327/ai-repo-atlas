# minhdevtry/agy-byom

⭐ 175 · Go · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/minhdevtry/agy-byom) · [官网](https://www.npmjs.com/package/agy-byom) · 个人维护

**向 Google Antigravity 接入自定义模型密钥的本地网关**

以本地回环网关加 sidecar 插件形式运行，将用户自有的 API 密钥、本地 LLM 与 ChatGPT 订阅账户接入官方 Google Antigravity App 2.0/IDE/CLI，使自定义模型出现在模型选择器、Orchestrator/Executor 与 /swarm 中。支持 Anthropic Messages、OpenAI Chat Completions 与 Responses API 协议，自动探测 Ollama/LM Studio/vLLM/llama.cpp 本地服务，提供 5 页 BYOM Studio 管理面板与 CLI。不修改 Antigravity 二进制与 app.asar，流量留在 127.0.0.1:24180，不读取 Google OAuth 令牌。提供安装脚本下载二进制并以 systemd/LaunchAgent/Startup 注册后台服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制网关覆盖 Antigravity App 2.0、IDE 与 CLI，零补丁接入
- 多账户 ChatGPT OAuth 池轮换、429 冷却与实时配额条
- 自动探测 Ollama / LM Studio / vLLM / llama.cpp 本地运行时
- 支持 9 种 subagent 路由与 thinking efforts 的 BySubagent 配置

## 适用场景

- 用自己的 API 密钥或本地模型在 Antigravity 中替代/补充官方模型额度
- 把多个 ChatGPT 订阅账户组成池并查看各账户实时配额
- 在 Antigravity 的 /swarm 中混用 BYOM 与原生模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: A local gateway and Antigravity sidecar plugin by minhdevtry that runs your own API keys, local LLMs (Ollama, LM St
> L40: - **Any provider protocol:** Anthropic Messages (`/v1/messages`, sliding prompt-cache breakpoints, adaptive thinkin
> L99:  - **Add API provider:** choose a preset (OpenAI, OpenAI Responses, Anthropic, OpenRouter, DeepSeek, Groq, Together

## 星数曲线

```mermaid
xychart-beta
    title "minhdevtry/agy-byom 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 191
    line [12, 89, 120, 128, 137, 141, 145, 152, 154, 159, 165, 171, 175]
```

2026-12-02 12 → 2026-12-17 175（+163）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8ec6e2c3e42c` · [字段定义](../../DATASET.md)*
