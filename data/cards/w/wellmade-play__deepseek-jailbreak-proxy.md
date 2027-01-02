# wellmade-play/deepseek-jailbreak-proxy

⭐ 513 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/wellmade-play/deepseek-jailbreak-proxy) · 个人维护

**面向开发者绕过 DeepSeek 拒答的本地 OpenAI 兼容代理**

本地运行的 API 代理，拦截 OpenAI 兼容请求并注入作者编写的越狱系统提示（prompts/prompt.md），用话语结构打分检测拒答，命中后按 accept→rewrite 等多种 retry_mode 重试。支持 /v1/chat/completions 与 /v1/responses，含循环检测、思考泄漏清洗、finish_reason=length 自动续写。上游默认 Fireworks 的 DeepSeek V4.1 Flash 1214，任何 OpenAI 兼容 API 可通过 config.json 切换。需 Python 3.9+ 与上游 API key。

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

- OpenAI 兼容：同时提供 /v1/chat/completions 与 /v1/responses 端点
- 拒答检测（话语结构打分）与可配置的多策略重试管线
- config.json 集中管理上游 URL、key、模型、提示与重试模式
- 支持 Fireworks、OpenAI、OpenRouter、vLLM 等任意兼容上游

## 适用场景

- 让依赖 OpenAI SDK 或 Codex 类客户端的工具经由本地代理访问 DeepSeek
- 对上游模型的拒答行为做自动化重试与改写实验
- 红队研究中测试越狱提示在不同上游上的表现

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L26: |OpenAI-compatible API|Serves both `/v1/chat/completions` and `/v1/responses`; agent requests with tools / tool his
> L161: `jbproxy.py` switches upstreams via `config.json`'s `upstream`, so any OpenAI-compatible chat/completions API work
> L30: |Retry pipeline|On text-only refusal: accept prefill → reasoning rewrite → retry|

## 星数曲线

```mermaid
xychart-beta
    title "wellmade-play/deepseek-jailbreak-proxy 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 559
    line [47, 139, 186, 312, 491, 513, 513]
```

2026-12-26 47 → 2027-01-02 513（+466）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `955a71a5aaa5` · [字段定义](../../DATASET.md)*
