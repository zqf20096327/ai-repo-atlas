# vahapogut/antigravity-add-model

⭐ 334 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/vahapogut/antigravity-add-model) · [官网](https://ipeclabs.com) · 个人维护

**为 Google Antigravity 桌面应用与 IDE 添加自定义 LLM 提供商的代理补丁**

通过本地代理拦截 Antigravity 的 Cloud Code 流量，在不改动原生功能的前提下把 OpenAI、Anthropic、Gemini、OpenRouter 等托管 API 与 Ollama、LM Studio、vLLM 等本地服务加入模型列表；安装器保留原应用运行时、生成版本备份并支持回滚。附带可选网关（请求/会话历史、fallback 链、成本估算、浏览器面板）、Google 账号池管理与模型发现功能。README 明确标注为非官方插件，可能违反 Google 服务条款并存在账号被暂停的风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地代理拦截 Cloud Code API，原生模型请求按原样转发
- 预置目录覆盖多模型服务、托管 API 与本地服务器（Ollama/llama.cpp/vLLM 等）
- 可选网关提供 fallback 链、请求历史与 Web 仪表盘
- 安装器保留备份并在部署失败时回滚

## 适用场景

- 在 Antigravity 中接入自有 API key 的托管模型
- 通过本地 Ollama/vLLM 服务运行本地模型
- 为多个 Google 账号配置账号池并管理配额
- 通过网关远程访问与共享模型配置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Model management for the desktop app, Antigravity IDE, and an optional gateway.
> L20: Add external API providers and local models alongside Antigravity's built-in models. Configure them in Settings, sw
> L46: |**Connect your providers**|OpenAI, Anthropic, Gemini, OpenRouter, Cloudflare Workers AI, and other compatible APIs

## 星数曲线

```mermaid
xychart-beta
    title "vahapogut/antigravity-add-model 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 189 --> 347
    line [202, 204, 209, 208, 210, 212, 217, 225, 229, 230, 237, 247, 260, 267, 273, 280, 282, 285, 289, 301, 315, 321, 326, 329, 334, 334]
```

2026-11-18 202 → 2026-12-17 334（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a811a709c6e1` · [字段定义](../../DATASET.md)*
