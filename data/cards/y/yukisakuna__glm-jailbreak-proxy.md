# yukisakuna/glm-jailbreak-proxy

⭐ 3 · Python · 推送 2026-12-30 · [GitHub](https://github.com/yukisakuna/glm-jailbreak-proxy) · 个人维护

**为 GLM 模型提供 OpenAI 兼容代理与拒绝重试流水线**

deepseek-jailbreak-proxy 的 fork，以本地代理形式在 GLM 与客户端之间转发请求：提供 OpenAI 兼容的 chat/completions 与 responses 端点、SSE 流式输出、注入系统提示词、基于话语结构打分的拒绝检测、多级重试与 fallback、幻觉检测及 finish_reason=length 续写拼接。上游与 API key 经 config.json 配置，支持任意 OpenAI 兼容 API。Python 3.9+ 运行，含基准脚本与 CLI。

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

- OpenAI 兼容 API（/v1/chat/completions 与 /v1/responses），支持流式与工具调用
- 拒绝检测与多模式重试流水线（accept / accept+rewrite / reinject / prefill）
- 幻觉/离题检测与静默拒绝（空 content）处理
- config.json 集中管理上游 URL、key、模型与重试策略，支持任意 OpenAI 兼容上游

## 适用场景

- 将本地代理接入 Codex 等客户端作为模型提供方
- 在不同 OpenAI 兼容服务商之间切换上游配置
- 对代理运行重复提示基准测试统计拒绝率

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: An API-proxy-style pipeline for jailbreaking **GLM-5.3 / GLM-5.4** (Zhipu GLM) and other reasoning models.
> L29: |OpenAI-compatible API|Serves both `/v1/chat/completions` and `/v1/responses`|
> L126: |`upstream.base_url`|string|OpenCode Zen Go|Upstream API base URL (`/chat/completions` is appended). Any OpenAI-co

## 星数曲线

```mermaid
xychart-beta
    title "yukisakuna/glm-jailbreak-proxy 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c6de3f1c2c38` · [字段定义](../../DATASET.md)*
