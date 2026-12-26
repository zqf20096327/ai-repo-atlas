# wellmade-play/deepseek-jailbreak-proxy

⭐ 139 · Python · 推送 2026-12-26 · [GitHub](https://github.com/wellmade-play/deepseek-jailbreak-proxy) · 个人维护

**面向 DeepSeek 的 OpenAI 兼容本地代理，带拒答检测与重试管线**

本地运行的 API 代理，暴露 OpenAI 格式的 /v1/chat/completions 与 /v1/responses 端点，向上游转发请求前注入 prompts/prompt.md 系统提示词。内置基于话语结构打分的拒答检测（0–1 分，阈值 0.55，模糊区间可调用 LLM 判别），拒答时按 accept/accept+rewrite/reinject/prefill 四种模式重写 reasoning_content 后重试；另提供清理思考泄漏、长度续写拼接与 jbharness.py CLI。要求 Python 3.9+，上游默认指向 Fireworks，可经 config.json 切换为任意 OpenAI 兼容 API。定位为越狱/red-teaming 研究工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容代理，同时提供 Chat Completions 与 Responses API（支持流式与工具调用）
- 基于话语结构打分的拒答检测，模糊区间可用 LLM 单词判别
- 四种拒答重试模式：accept / accept+rewrite / reinject / prefill
- config.json 可切换任意 OpenAI 兼容上游，自动吸收字段名差异

## 适用场景

- 对 DeepSeek 等模型做越狱/red-teaming 研究
- 为 Codex 等客户端接入本地代理端点
- 批量测试模型拒答行为并捕获原始 payload

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L26: |OpenAI-compatible API|Serves both `/v1/chat/completions` and `/v1/responses`|
> L123: `jbproxy.py` switches upstreams via `config.json`'s `upstream`, so any OpenAI-compatible chat/completions API work
> L279: ## Refusal Detection


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e27dd650f642` · [字段定义](../../DATASET.md)*
