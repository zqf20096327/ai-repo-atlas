# vahapogut/antigravity-add-model

⭐ 360 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/vahapogut/antigravity-add-model) · [官网](https://ipeclabs.com) · 个人维护

**为 Google Antigravity 接入自定义/本地 LLM 的代理补丁**

针对 Google Antigravity 的非官方补丁：本地代理拦截其内部 Cloud Code API 请求，使外部 API 提供商与本地模型（如 Ollama、vLLM、LM Studio）可与内置模型并列配置，通过设置页管理和切换模型。可选网关提供请求历史、备用模型链与浏览器仪表盘；安装器保留版本备份并可回滚。README 明示此用法可能违反 Google 服务条款，账号有被暂停的风险。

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

- 本地代理拦截 Cloud Code API，改变 Antigravity 收到的模型列表
- 支持 OpenAI/Anthropic/Gemini 等托管 API 与 Ollama/LM Studio/vLLM 等本地服务
- 可选网关提供路由、历史、备用链与浏览器仪表盘
- 安装器保留版本备份并支持失败回滚

## 适用场景

- 在 Antigravity 中使用自己的本地模型替代内置模型
- 为 IDE 配置 OpenRouter 等多模型服务并按需切换
- 需要请求历史与备用模型链时启用网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: Add external API providers and local models alongside Antigravity's built-in models. Configure them in Settings, sw
> L49: |**Connect your providers**|OpenAI, Anthropic, Gemini, OpenRouter, Cloudflare Workers AI, and other compatible APIs
> L103: You need the **standalone Antigravity desktop app**, Git, and **Node.js 22.13 or newer**. This Node version covers

## 星数曲线

```mermaid
xychart-beta
    title "vahapogut/antigravity-add-model 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 216 --> 374
    line [229, 230, 237, 247, 260, 267, 273, 280, 282, 285, 289, 301, 315, 321, 326, 329, 334, 337, 339, 340, 344, 355, 356, 357, 361, 361]
```

2026-11-27 229 → 2026-12-26 361（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `031ff1502c06` · [字段定义](../../DATASET.md)*
