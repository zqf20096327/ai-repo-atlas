# vahapogut/antigravity-add-model

⭐ 361 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/vahapogut/antigravity-add-model) · [官网](https://ipeclabs.com) · 个人维护 · 中文 README

**让 Antigravity 接入自定义 LLM 提供商的代理补丁**

面向 Google Antigravity 的非官方附加组件：以本地代理拦截其 Cloud Code 流量，在应用内添加 OpenAI、Anthropic、Gemini、OpenRouter 及本地服务（Ollama、LM Studio、vLLM 等）等自定义模型，支持设置页配置、聊天选择器切换。可选网关提供请求历史、fallback 链、熔断、Web 仪表盘与远程访问；含 Google 账号池管理、上下文估算、诊断面板。需 Node.js 22.13+，从源码构建后运行部署脚本打补丁。README 明确提示可能违反 Google 服务条款，账号有被暂停风险。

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

- 本地代理拦截 Antigravity Cloud Code API，添加外部与本地模型
- 可选网关：请求历史、fallback 链、熔断器与浏览器仪表盘
- 支持本地服务发现（Ollama/LM Studio/llama.cpp/vLLM 等）与模型目录拉取
- 部署脚本保留版本备份并支持失败回滚

## 适用场景

- 在 Antigravity 中使用自有的 API key 接入 OpenAI/Anthropic 等服务商
- 让 Antigravity 调用 Ollama 等本地运行的模型
- 通过网关仪表盘查看请求历史、成本估算并配置 fallback 链

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: Add external API providers and local models alongside Antigravity's built-in models. Configure them in Settings, sw
> L47: |**Connect your providers**|OpenAI, Anthropic, Gemini, OpenRouter, Cloudflare Workers AI, and other compatible APIs

## 星数曲线

```mermaid
xychart-beta
    title "vahapogut/antigravity-add-model 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 212 --> 374
    line [225, 229, 230, 237, 247, 260, 267, 273, 280, 282, 285, 289, 301, 315, 321, 326, 329, 334, 337, 339, 340, 344, 355, 356, 357, 361]
```

2026-11-26 225 → 2026-12-25 361（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `484f1576a5c8` · [字段定义](../../DATASET.md)*
