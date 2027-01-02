# wellmade-play/deepseek-jailbreak-proxy

⭐ 530 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/wellmade-play/deepseek-jailbreak-proxy) · 个人维护

**针对 DeepSeek 的越狱代理：注入越狱提示词并检测拒答自动重试**

本地运行的 OpenAI 兼容 API 代理，向每个请求注入越狱系统提示词（prompts/prompt.md），对话语结构打分做拒答检测；命中拒答后按 accept/rewrite 等重试模式（accept+rewrite/reinject/prefill/cite/opencode 六种）重试，并清理思考泄漏标记、自动续写截断回复。上游可为任意 OpenAI 兼容 API，经 config.json 切换。针对 DeepSeek V4.1 Flash 1214 经 Fireworks API 验证。需要 Python 3.9+ 与上游 API key。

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

- OpenAI 兼容 API（/v1/chat/completions 与 /v1/responses）
- 话语结构评分的拒答检测与六种重试模式管道
- 代理循环检测、思考泄漏清理与 finish_reason=length 自动续写
- config.json 集中管理上游、密钥、模型与重试策略，支持多 provider 配置文件

## 适用场景

- 为本地工具链提供注入越狱提示词的 OpenAI 兼容端点
- 针对 DeepSeek V4.1 Flash 1214 做拒答重试与越狱提示词研究
- 在 OpenAI / OpenRouter / GLM / 本地 vLLM 等上游间切换测试

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: An API-proxy-style pipeline for jailbreaking DeepSeek V4.1 Flash 1214!
> L26: |OpenAI-compatible API|Serves both `/v1/chat/completions` and `/v1/responses`; every request gets the system prompt
> L102: |`upstream.base_url`|string|Fireworks|Upstream API base URL (`/chat/completions` is appended). Any OpenAI-compatib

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e45ff77478af` · [字段定义](../../DATASET.md)*
