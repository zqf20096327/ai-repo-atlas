# wellmade-play/deepseek-jailbreak-proxy

⭐ 491 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wellmade-play/deepseek-jailbreak-proxy) · 个人维护

**面向 DeepSeek 的 OpenAI 兼容本地代理，注入越狱提示并处理拒答重试**

本地运行的 API 代理，对外提供 /v1/chat/completions 与 /v1/responses 两个 OpenAI 兼容端点，内部将请求转发到上游（默认 Fireworks 上的 DeepSeek V4.1 Flash 1214），并把 prompts/prompt.md 注入 system/instructions。核心机制包括基于话语结构的拒答检测、多种重试模式（accept/accept+rewrite/reinject/prefill/cite/opencode）、思考文本清洗、finish_reason=length 时的续写拼接。上游通过 config.json 切换，任何 OpenAI 兼容 API 均可接入；需 Python 3.9+，密钥经环境变量或配置文件提供。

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

- OpenAI 兼容端点：/v1/chat/completions 与 /v1/responses
- 拒答检测（话语结构打分）与 6 种重试模式
- config.json 集中管理上游 URL、密钥、模型与重试策略，支持任意 OpenAI 兼容上游
- --plaintext 预设补偿非标准 SSE 上游行为

## 适用场景

- 让只支持 OpenAI SDK 的客户端通过本地代理访问 DeepSeek 上游
- 对上游拒答行为做自动化检测与重试
- 为 opencode 等 coding agent 客户端配置兼容上游

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L26: |OpenAI-compatible API|Serves both `/v1/chat/completions` and `/v1/responses`|
> L161: `jbproxy.py` switches upstreams via `config.json`'s `upstream`, so any OpenAI-compatible chat/completions API work
> L29: |Retry pipeline|On refusal: accept prefill → reasoning rewrite → retry|

## 星数曲线

```mermaid
xychart-beta
    title "wellmade-play/deepseek-jailbreak-proxy 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 535
    line [47, 139, 186, 312, 491]
```

2026-12-26 47 → 2026-12-31 491（+444）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5ad1bd4bbc65` · [字段定义](../../DATASET.md)*
