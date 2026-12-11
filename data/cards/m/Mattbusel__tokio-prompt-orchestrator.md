# Mattbusel/tokio-prompt-orchestrator

⭐ 61 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Mattbusel/tokio-prompt-orchestrator) · [官网](https://mattbusel.github.io/tokio-prompt-orchestrator/) · 个人维护 · 中文 README

**Rust 编写的 LLM 代理：拦截重复 prompt、控制重试预算**

位于 LLM API 与客户端之间的 Rust 代理，提供重复 prompt 去重（5 分钟窗口内相同请求复用缓存，x-orchestrator-fresh 可强制新采样）、以美元计的重试预算控制（--retry-budget，4xx 不重试）、调用前预占支出上限、上游宕机时快速失败等机制。支持 Anthropic、OpenAI 及任意 OpenAI 兼容上游，客户端无需改代码即可接入。限制：只服务单一模型，忽略请求中的 model、temperature、max_tokens 参数。提供 Docker、Helm、cargo 安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 重复 prompt 默认只向上游发送一次（含 5 分钟窗口内的采样请求去重）
- 以美元为单位的重试预算上限（--retry-budget），4xx 响应不重试
- 调用前预占支出上限，上游宕机快速失败
- OpenAI 客户端无需改代码即可切换接入

## 适用场景

- 为多 agent 工作流在客户端与 LLM API 之间做缓存与支出控制
- 限制 agent 场景中重复调用造成的 API 花费
- 以 OpenAI 兼容方式接入 OpenRouter、Groq、vLLM 等上游

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # tokio-prompt-orchestrator: the proxy in front of your LLM should not be the slow part
> L11: - Sends the same prompt once. Since 3.0 that includes sampled requests: an identical request inside the 5-minute wi
> L15: - Works with Anthropic, OpenAI, llama.cpp, vLLM

## 星数曲线

```mermaid
xychart-beta
    title "Mattbusel/tokio-prompt-orchestrator 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-20", "2026-12-10", "2026-12-11"]
    y-axis "stars" 59 --> 63
    line [60, 61, 62, 61, 61]
```

2026-11-12 60 → 2026-12-11 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d4bf0eb10804` · [字段定义](../../DATASET.md)*
