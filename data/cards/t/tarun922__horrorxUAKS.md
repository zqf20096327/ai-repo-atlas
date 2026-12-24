# tarun922/horrorxUAKS

⭐ 5 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tarun922/horrorxUAKS) · [官网](https://tarun922.github.io/horrorxUAKS/) · 个人维护

**给 AI agent 的统一密钥网关：轮换与降级路由不断线**

在自有 provider 密钥前提供单一 OpenAI 兼容端点的本地网关：密钥达限自动切换下一把，路由内模型失败依次降级，支持流式透传与流式降级（首字节前）。密钥以 AES-256-GCM 加密存储并绑定 provider 地址，客户端按 agent 发放可撤销密钥；提供 Web 管理面板、Firebase 多机同步、Cloudflare 隧道公网地址，零运行时依赖，Node.js 18.17+ 运行。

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

- 52 个内置 provider 预设，兼容任意 OpenAI 兼容 URL 与本地运行时
- 密钥轮换四种策略与冷却机制，吊销密钥自动禁用
- 模型链式降级路由，流式响应中首字节前仍可切换
- AES-256-GCM 静态加密，不存储提示与回复内容

## 适用场景

- 多个 agent 共享一套 provider 密钥而不外泄
- 免费额度密钥用尽后自动切换下一把不断线
- 多台机器通过 Firebase 同步同一密钥库
- 本地 Ollama 作为降级末选路由

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **HorrorX Unified API Key System.** One OpenAI-compatible address in front of every AI provider key you own. When a 
> L55: - **52 providers built in**, plus any OpenAI-compatible URL: OpenRouter, AIHubMix, Groq, xAI, Xiaomi MiMo, Gemini, 

## 星数曲线

```mermaid
xychart-beta
    title "tarun922/horrorxUAKS 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-12 3 → 2026-12-24 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ec779dcb6cba` · [字段定义](../../DATASET.md)*
