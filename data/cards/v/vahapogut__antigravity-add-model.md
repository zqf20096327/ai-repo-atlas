# vahapogut/antigravity-add-model

⭐ 285 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/vahapogut/antigravity-add-model) · [官网](https://ipeclabs.com) · 个人维护

**为 Google Antigravity 接入自定义 LLM 供应商的代理补丁**

针对 Google Antigravity 的非官方插件：通过本地代理拦截其 Cloud Code API 流量，在设置中添加外部 API 供应商与本地模型，并在聊天选择器中切换。提供可选网关（请求历史、fallback 链、浏览器仪表盘）、Google 账号池、子代理自定义模型路由、请求重试与熔断。安装方式为源码构建后打补丁，带备份与回滚机制。README 明确警告该用法可能违反 Google 服务条款，账号存在被暂停的风险。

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

- 本地代理拦截 Cloud Code API，添加 OpenAI/Anthropic/Gemini/Ollama 等供应商
- 可选网关：路由、历史、fallback 链与浏览器仪表盘
- 本地模型发现与供应商目录在线拉取
- 安装器做版本备份并支持回滚

## 适用场景

- 在 Antigravity 中使用本地 Ollama/LM Studio 模型
- 接入自有 API key 的第三方模型供应商
- 通过账号池管理多个 Google 账号的配额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Model management for the desktop app, Antigravity IDE, and an optional gateway.
> L20: Add external API providers and local models alongside Antigravity's built-in models. Configure them in Settings, sw
> L44: |**Connect your providers**|OpenAI, Anthropic, Gemini, OpenRouter, Cloudflare Workers AI, and other compatible APIs

## 星数曲线

```mermaid
xychart-beta
    title "vahapogut/antigravity-add-model 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 148 --> 297
    line [160, 175, 181, 187, 191, 192, 194, 199, 202, 204, 209, 208, 210, 212, 217, 225, 229, 230, 237, 247, 260, 267, 273, 280, 282, 285, 285]
```

2026-11-08 160 → 2026-12-08 285（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3d4c959f5f78` · [字段定义](../../DATASET.md)*
