# minhdevtry/agy-byom

⭐ 145 · Go · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/minhdevtry/agy-byom) · 个人维护

**为 Google Antigravity 接入自定义 OpenAI/Anthropic 兼容模型的本地网关**

本地回环网关与 sidecar 插件，将用户自有 API key、本地 LLM 运行时（Ollama/LM Studio/vLLM/llama.cpp）及 ChatGPT 订阅账号接入官方 Google Antigravity App 2.0/IDE/CLI，使自定义模型出现在模型选择器、Orchestrator/Executor 槽位与 /swarm 中。不修改 Antigravity 二进制，通过 shell 环境钩子与官方插件集成；流量限定在 127.0.0.1:24180，凭据存于本地 0600 文件。Go 编写的单一二进制，跨 Linux/macOS/Windows。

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

- 支持 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses 三种协议
- 多账号 ChatGPT 订阅池轮换（Fill-First/Round-Robin）与 429 冷却
- 自动探测本地 Ollama/LM Studio/vLLM/llama.cpp 服务器
- 5 标签 BYOM Studio 管理界面与只读 MCP 服务器

## 适用场景

- 用自己的 API key 在 Antigravity 中运行 DeepSeek、OpenRouter 等模型
- 将本地 GPU 上的 Ollama 模型接入 Antigravity 工作流
- 多账号 ChatGPT 配额池轮换管理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: A local gateway and Antigravity sidecar plugin by minhdevtry that runs your own API keys, local LLMs (Ollama, LM St
> L40: - **Any provider protocol:** Anthropic Messages (`/v1/messages`, sliding prompt-cache breakpoints, adaptive thinkin

## 星数曲线

```mermaid
xychart-beta
    title "minhdevtry/agy-byom 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 153
    line [12, 89, 120, 128, 137, 141, 141]
```

2026-12-02 12 → 2026-12-08 141（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6ef0de934644` · [字段定义](../../DATASET.md)*
