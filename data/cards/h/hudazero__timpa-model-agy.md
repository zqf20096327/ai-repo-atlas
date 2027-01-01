# hudazero/timpa-model-agy

⭐ 3 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hudazero/timpa-model-agy) · 个人维护

**Antigravity 插件：接入自选模型提供商替换默认模型**

Antigravity 的插件，将用户自选提供商的模型替换 Google 默认模型，模型出现在模型菜单并可被 Orchestrator 使用，全部配置在 Antigravity 内插件页面完成。支持预置提供商列表与 OpenAI/Anthropic 格式的自定义端点，可同时配置多个提供商与模型，提供模型能力自动检测、真实请求测试、用量统计、后台任务模型选择与设置迁移。通过 agy CLI 安装，本地服务器仅监听 127.0.0.1。激活期间默认 Google 账户模型不可用，Antigravity 最多容纳 32 个模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 ChatGPT 订阅、OpenAI/Anthropic 格式端点与本地 Ollama/LM Studio 等多种接入方式
- 模型能力自动检测（思考等级、读图）与真实小请求测试
- 多提供商多模型并存，附用量统计与设置迁移
- 本地服务器仅监听 127.0.0.1:20148

## 适用场景

- 在 Antigravity 中用自有 API key 的模型替换默认 Google 模型
- 通过 OpenAI 兼容端点接入本地模型或自建服务
- 按月度用量挑选不同提供商的模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Plugin Antigravity untuk mengganti model bawaan Google dengan model dari penyedia pilihan Anda. Modelnya muncul di m
> L5: Penyedia yang didukung: paket ChatGPT, OpenAI, Anthropic, Google Gemini, OpenRouter, DeepSeek, Groq, Mistral, xAI, M
> L188: |`lib/providers.mjs`|Sambungan ke format OpenAI dan Anthropic|

## 星数曲线

```mermaid
xychart-beta
    title "hudazero/timpa-model-agy 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `01346e94fd27` · [字段定义](../../DATASET.md)*
