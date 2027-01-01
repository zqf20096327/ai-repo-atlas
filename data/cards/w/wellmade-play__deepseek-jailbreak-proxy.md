# wellmade-play/deepseek-jailbreak-proxy

⭐ 513 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/wellmade-play/deepseek-jailbreak-proxy) · 个人维护

**本地代理：对 DeepSeek 上游注入越狱提示并重试**

以 OpenAI 兼容 API 形式提供的本地代理流水线：向 /v1/chat/completions 与 /v1/responses 请求注入 prompts/prompt.md 系统提示，通过话语结构评分检测上游拒绝，并按 accept+rewrite 等多种 retry_mode 执行重试；另提供思考泄漏清理、finish_reason=length 自动续写、config.json 集中管理上游地址与密钥。目标模型为 DeepSeek V4.1 Flash 1214，经 Fireworks API 验证；依赖 Python 3.9+，经 ./run-proxy.sh 或 python3 jbproxy.py 启动。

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

- OpenAI 兼容端点 /v1/chat/completions 与 /v1/responses
- 基于话语结构评分的拒绝检测与多模式重试（accept/accept+rewrite/cite 等）
- 任意 OpenAI 兼容上游可通过 config.json 切换（含本地 vLLM）
- --plaintext 预设补偿 SSE 强制流式、工具忽略、思考耗尽预算等上游行为

## 适用场景

- 接入 opencode/Codex/OpenAI SDK 客户端使用本地代理调用 DeepSeek
- 在 Fireworks/OpenRouter/vLLM 等上游间切换配置
- 对上游拒绝行为做 red-teaming 研究实验

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L26: |OpenAI-compatible API|Serves both `/v1/chat/completions` and `/v1/responses`|
> L29: |Retry pipeline|On refusal: accept prefill → reasoning rewrite → retry|
> L159: `jbproxy.py` switches upstreams via `config.json`'s `upstream`, so any OpenAI-compatible chat/completions API work

## 星数曲线

```mermaid
xychart-beta
    title "wellmade-play/deepseek-jailbreak-proxy 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 559
    line [47, 139, 186, 312, 491, 513]
```

2026-12-26 47 → 2027-01-01 513（+466）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e8af7ca6f3bc` · [字段定义](../../DATASET.md)*
