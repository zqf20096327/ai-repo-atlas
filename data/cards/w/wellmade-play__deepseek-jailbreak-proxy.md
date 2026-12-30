# wellmade-play/deepseek-jailbreak-proxy

⭐ 312 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/wellmade-play/deepseek-jailbreak-proxy) · 个人维护

**面向 DeepSeek 模型的越狱代理管线：拒绝检测加重试**

一个 OpenAI 兼容的本地代理服务，监听 /v1/chat/completions 与 /v1/responses 端点。工作流程：向请求注入 prompts/prompt.md 系统提示，用话语结构打分（0–1 分、阈值 0.55，含 LLM 判官处理模糊区间）检测上游拒绝回复；命中拒绝时按 accept/accept+rewrite/reinject/prefill/cite 等 retry_mode 向 reasoning_content 注入内容并重试；另提供 </think> 泄漏清理与 finish_reason=length 自动续写。经 Fireworks API 在 DeepSeek V4.1 Flash 1214 Ultra-fast 上验证；Python 3.9+，通过 run-proxy.sh 或 python3 jbproxy.py 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容代理，支持 chat/completions 与 responses 端点（流式/工具/图像输入）
- 话语结构打分的拒绝检测（英文/日文开头语、停顿语、重定向等加权因子）
- 五种重试模式：accept / accept+rewrite / reinject / prefill / cite
- config.json 集中管理上游 URL、API key、模型与重试策略，任意 OpenAI 兼容 API 可作上游

## 适用场景

- 将本地代理接入 Codex 等 OpenAI SDK 客户端作为 model_provider
- 对上游模型输出做拒绝检测打分并自动重试
- 为不同上游提供商（OpenAI/OpenRouter/Together/Groq/vLLM 等）维护独立配置文件

## 场景标签

 · 领域:LLM 基础设施/API 代理

## 证据(README 行号)

> L26: |OpenAI-compatible API|Serves both `/v1/chat/completions` and `/v1/responses`|
> L29: |Retry pipeline|On refusal: accept prefill → reasoning rewrite → retry|
> L101: |`upstream.base_url`|string|Fireworks|Upstream API base URL (`/chat/completions` is appended). Any OpenAI-compatib

## 星数曲线

```mermaid
xychart-beta
    title "wellmade-play/deepseek-jailbreak-proxy 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 21 --> 338
    line [47, 139, 186, 312]
```

2026-12-26 47 → 2026-12-30 312（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6f7d02dbea28` · [字段定义](../../DATASET.md)*
